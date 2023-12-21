#  상품 Q&A 게시물 상세 페이지
📚 목차  
- [게시물 데이터 가져오기](#게시물-데이터-가져오기)  
- [게시물 삭제](#게시물-삭제)  
- [이전글, 다음글 가져오기](#이전글-다음글-가져오기)
- [댓글 데이터 가져오기](#댓글-데이터-가져오기)  
- [댓글 업로드](#댓글-업로드)   
- [댓글 수정](#댓글-수정)  
- [댓글 삭제](#댓글-삭제)  

## 게시물 데이터 가져오기
* `useParams`로 데이터 아이디값 찾고 해당 값으로 게시물 데이터 가져오기   

```js
   const { id } = useParams();

    // 현재 데이터
    const repliesCurrentData = async () => {
      const res = await axiosInstance.get(`/posts/${id}`);

      setCurrentData(res.data.item);
    };
```

## 게시물 삭제
* 서버에서 해당 아이디값 삭제

```js
 // 게시글 삭제이벤트
  const handleDelete = async () => {
    const result = confirm('삭제하시겠습니까?');

    if (result) {
      await axiosInstance.delete(`/posts/${id}`);

      toast('삭제되었습니다', {
        icon: '⭐',
        duration: 2000,
      });

      navigate(`${location.href.includes('qna') ? '/qna' : '/review'}`);
    }
  };
```

## 이전글, 다음글 가져오기
* 이전글, 다음글 상태값만들어 데이터 담아주기

```js
  const [prevData, setPrevData] = useState<Replies | null>(null);
  const [nextData, setNextData] = useState<Replies | null>(null);

    // 전체 데이터
    const repliesData = async () => {
      const res = await axiosInstance.get(`/posts?type=qna`);

      const qna = res.data.item;
      const currentQna = qna.filter((v: Replies) => v._id === Number(id));
      qna.forEach((v: Replies, i: number) => {
        if (v._id === Number(id)) {
          setCurrentIndex(i);
        }
      });

      setCurrentData(currentQna[0]);
      setPrevData(qna[currentIndex + 1]);
      setNextData(qna[currentIndex - 1]);
      setContent('');
    };
```

## 댓글 데이터 가져오기
* 해당 게시물의 replies 값 가져와서 렌더링

```js
    // 댓글 데이터
  useEffect(() => {
    const repliesData = async () => {
      const res = await axiosInstance.get(`/posts/${id}`);

      const commentData = res.data.item.replies;

      if (commentData) {
        const filterData = commentData.filter(
          (v: CommentData) => v.extra.boardId === Number(id)
        );

        setDeleteQnaComment(filterData);
      } else {
        setDeleteQnaComment([]);
      }
    };

    repliesData();
  }, [editStatus, id]);
```

## 댓글 업로드
* 회원인 경우에는 댓글 작성 가능, 아닐 경우 회원 에게만 댓글 작성 권한이 있다는 안내문 렌더링  

```js
// Qna 댓글업로드
  const uploadQnaComment = async (e: FormEvent) => {
    e.preventDefault();

    if (commentRef.current && commentRef.current.value) {
      const commentData = {
        _id: qnaComment.length + 1,
        user: {
          _id: userInfo!._id,
          name: userInfo!.name,
        },
        content: commentRef.current.value,
        createdAt: writeDate(),
        updatedAt: writeDate(),
        extra: {
          boardId: Number(id),
        },
      };

      const response = await axiosInstance.post(`/posts/${id}/replies`, {
        content: commentRef.current.value,
        extra: {
          boardId: Number(id),
        },
      });

      commentRef.current.value = '';

      if (response.data.ok === 1) {
        setQnaComment(commentData);

        toast('업로드하였습니다 :)', {
          icon: '⭐',
          duration: 2000,
        });
      }
    }
  };
```

## 댓글 수정
* 댓글 아이디값으로 댓글 수정 후 서버로 전송

```js
// 댓글 수정 이벤트
  const handleEditCompleteComment = async () => {
    const res = await axiosInstance.patch(
      `/posts/${type === 'review' ? 7 : id}/replies/${commentId}`,
      { content: inputContent }
    );

    if (res.data.ok === 1) {
      toast('수정되었습니다 :)', {
        icon: '✏️',
        duration: 2000,
      });

      setEdit(true);
      if (setStatus) {
        setStatus(!status);
      }
    }
  };
```

## 댓글 삭제
* 댓글 아이디값 replies 에서 삭제

```js
  // 댓글 삭제 이벤트
  const deleteComment = async (commentId: number) => {
    const result = confirm('삭제하시겠습니까?');

    if (result) {
      const res = await axiosInstance.delete(
        `/posts/${id}/replies/${commentId}`
      );

      if (res.data.ok === 1) {
        toast('삭제하였습니다 :)', {
          icon: '🗑️',
          duration: 2000,
        });

        const exceptComment = qnaComment.filter((v) => v._id !== commentId);
        setDeleteQnaComment(exceptComment);
      }
    }
  };
```