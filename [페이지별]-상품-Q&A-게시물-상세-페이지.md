#  상품 Q&A 게시물 상세 페이지
📚 목차  
- [게시물 데이터 가져오기](#게시물-데이터-가져오기)  
- [댓글 데이터 가져오기](#댓글-데이터-가져오기)  
- [댓글 업로드](#댓글-업로드)   

## 게시물 데이터 가져오기
* `useParams`로 데이터 아이디값 찾고 해당 값으로 게시물 데이터 가져오기   
* 후기 api 는 수정, 삭제 기능이 없어서 게시물 수정, 삭제 불가능

```js
     // 전체 데이터
    const repliesData = async () => {
      const res = await axiosInstance.get(`/replies/all`);

      const review = res.data.item;
      const filterReview = review.filter(
        (v: Replies) => v.extra?.type === 'review'
      );
      const currentQna = filterReview.filter(
        (v: Replies) => v._id === Number(id)
      );
      filterReview.forEach((v: Replies, i: number) => {
        if (v._id === Number(id)) {
          setCurrentIndex(i);
        }
      });

      setCurrentData(currentQna[0]);
      setPrevData(filterReview[currentIndex + 1]);
      setNextData(filterReview[currentIndex - 1]);
    };

    repliesCurrentData();
    repliesData();
  }, [currentIndex, id]);
```

## 댓글 데이터 가져오기
* 해당 게시물의 아이디값과 일치한 댓글 데이터 가져오기

```js
  // 댓글 데이터
  useEffect(() => {
    const repliesData = async () => {
      const res = await axiosInstance.get(`/posts/7`);

      const commentData = res.data.item.replies;

      if (commentData) {
        const filterComment = commentData.filter(
          (v: Replies) => v.extra?.boardId === Number(id)
        );
        setDeleteReviewComment(filterComment);
      }
    };

    repliesData();
  }, [editStatus, id]);
```

## 댓글 업로드
* 회원인 경우에는 댓글 작성 가능, 아닐 경우 회원 에게만 댓글 작성 권한이 있다는 안내문 렌더링  
* 후기 api 는 댓글 기능이 없어서 "/posts"에 후기 댓글 전용 데이터 생성 후 업로드
* 댓글 기능이 없어서 수정, 삭제 불가능

```js
// Review 댓글업로드
  const uploadReviewComment = async (e: FormEvent) => {
    e.preventDefault();

    if (commentRef.current && commentRef.current.value) {
      const commentData = {
        _id: reviewComment.length + 1,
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

      const response = await axiosInstance.post('/posts/7/replies', {
        content: commentRef.current.value,
        extra: {
          boardId: Number(id),
        },
      });

      commentRef.current.value = '';

      if (response.data.ok === 1) {
        setReviewComment(commentData);

        toast('업로드하였습니다 :)', {
          icon: '⭐',
          duration: 2000,
        });
      }
    }
  };
```


