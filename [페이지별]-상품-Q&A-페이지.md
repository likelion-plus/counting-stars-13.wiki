# 상품 Qna 페이지
📚 목차  
- [공지 목록 가져오기] ($공지-목록-가져오기)  
- [Qna 목록 가져오기](#Qna-목록-가져오기)  
- [페이지네이션](#페이지네이션)  
- [검색](#검색)  

## 공지 목록 가져오기
* type = "notice" 인 목록을 서버에서 가져온 후 아이디값으로 정렬 후 렌더링

```js
  // 공지 데이터
  useEffect(() => {
    const getReplies = async () => {
      const res = await axiosInstance.get('/posts?type=notice');

      const sortNotice = sortQnaReviewData(res.data.item);

      setNotice(sortNotice);
    };

    getReplies();
  }, []);

  return notice.map((v, i) => (
    <EachPost
      key={i}
      link={
        collection === 'qna' ? `/qnaNotice/${v._id}` : `/reviewNotice/${v._id}`
      }
      tag={(v as Replies).extra?.tag}
      title={(v as Replies).title}
      writer="별해달"
      date={(v as Replies).updatedAt?.split(' ')[0]}
      collection={collection}
    />
  ));
```

## Qna 목록 가져오기
* 기존 Axios로만 가져오던 Qna 목록을 TanStack Query를 사용해 서버에서 데이터를 가져옴
```js
  useEffect(() => {
    const getReplies = async () => {
      const res = await axiosInstance.get('/posts?type=qna');

      const sortQna = dateSortQnaReviewData(res.data.item);

      setAllData(sortQna);
      setDataLength(sortQna.length);
      setPageNumber(1);
      setPageData(sortQna.slice(0, 10));
      setDataLengthPage(Math.ceil(sortQna.length / 10));
    };

    getReplies();
  }, [setAllData]);
```

```js
  const getQna = (pageNum: number) => {
    return axiosInstance.get(`/posts?type=qna&page=${pageNum}&limit=10`);
  };

  const { isLoading, data } = useQuery({
    queryKey: ['posts', currentPage],
    queryFn: () => getQna(currentPage),
    staleTime: 5000,
  });

  useEffect(() => {
    setAllData(data?.data.item);
    setDataLength(data?.data.pagination.total);
    setDataLengthPage(Math.ceil(data?.data.pagination.total / 10));
  }, [data?.data.item, setAllData]);

              {allData &&
                allData.map((v, i) => (
                  <EachPost
                    key={i}
                    tag={dataLength - i}
                    title={(v as Replies).title}
                    writer={setAnonymousName((v as Replies).user?.name)}
                    date={(v as Replies).updatedAt?.split(' ')[0]}
                    itemLink={(v as Replies).product_id}
                    item={(v as Replies).product?.name}
                    itemImg={(v as Replies).product?.image}
                    link={`/qna-detail/${v._id}`}
                    attachFile={
                      (v as Replies).extra?.attachFile
                        ? (v as Replies).extra?.attachFile
                        : ''
                    }
                  />
                ))}
            </tbody>
          </table>
          {isLoading && (
            <p className="text-center pb-5">데이터를 불러오는 중입니다</p>
          )}
          {allData && allData.length === 0 && (
            <p className="text-center py-5">검색 결과가 없습니다 : ）</p>
          )}
```

## 페이지네이션
* api의 페이지네이션 기능을 활용하여 한 페이지 당 10개의 게시글을 가져옴
* 데이터 전체는 10개로 나누어 페이지 나누기
* 처음으로, 이전으로, 다음으로, 마지막으로 페이지 이동 구현

```js
  const getQna = (pageNum: number) => {
    return axiosInstance.get(`/posts?type=qna&page=${pageNum}&limit=10`);
  };

  const { isLoading, data } = useQuery({
    queryKey: ['posts', currentPage],
    queryFn: () => getQna(currentPage),
    staleTime: 5000,
  });

function QueryPaginationLength({ length }: { length: number }) {
  const { pageNumber, setPageNumber, setCurrentPage } = useData();

  const setPagination = (i: number) => {
    setPageNumber(i + 1);
    setCurrentPage(i + 1);
  };

  return (
    <>
      {Array(length)
        .fill('')
        .map((_, i) => (
          <button
            key={i}
            type="button"
            className={`hover:bg-starPink hover:text-white px-2 rounded-sm ${
              pageNumber === i + 1 ? 'bg-starPink text-white' : ''
            }`}
            onClick={() => setPagination(i)}
          >
            {i + 1}
          </button>
        ))}
    </>
  );
}
```

## 검색
- 데이터 검색 성공 시 데이터 렌더링
- 검색 실패 시 검색결과 없다는 안내문 렌더링
- 아무것도 입력 안 할 경우 다시 전체 데이터 렌더링

```js
  const searchData = () => {
    return axiosInstance.get(
      `/posts?type=qna&keyword=${searchRef.current && searchRef.current.value}`
    );
  };

  const getQna = () => {
    return axiosInstance.get(`/posts?type=qna&page=1&limit=10`);
  };

  const { refetch } = useQuery({
    queryKey: ['posts'],
    queryFn: searchData,
    enabled: false,
    onSuccess: (data) => {
      setAllData(data?.data.item);
      setDataLength(data?.data.item.length);
      setPageNumber(0);
    },
  });

  const { refetch: totalRefetch } = useQuery({
    queryKey: ['posts'],
    queryFn: getQna,
    enabled: false,
    onSuccess: (data) => {
      setAllData(data?.data.item);
      setDataLength(data?.data.pagination.total);
      setDataLengthPage(Math.ceil(data?.data.pagination.total / 10));
      setPageNumber(1);
    },
  });

  // 검색하기
  const handleSearch = () => {
    if (searchRef.current && searchRef.current.value === '') {
      totalRefetch();
    } else {
      refetch();
    }
  };
```