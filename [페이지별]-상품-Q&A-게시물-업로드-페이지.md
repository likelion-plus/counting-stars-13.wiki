# 상품 Q&A 게시물 업로드 페이지
📚 목차  
- [상품 선택하기](#상품-선택하기)  
- [전체 상품 검색기능](#전체-상품-검색기능)  
- [Qna 업로드](#Qna-업로드)  

## 상품 선택하기
* 상품 선택할 수 있는 모달창   
* 선택 후 상품 렌더링  
* 전체 상품 데이터 서버에서 가져온 후 페이지네이션 기능을 활용하여 10개의 데이터만 보여주기

```js
  const getProducts = (pageNum: number) => {
    return axiosBase.get(`/products?page=${pageNum}&limit=10`);
  };

  const { isLoading, data } = useQuery({
    queryKey: ['products', currentPage],
    queryFn: () => getProducts(currentPage),
  });

  useEffect(() => {
    setDataLength(data?.data.pagination.total);
    setDataLengthPage(Math.ceil(data?.data.pagination.total / 10));
    setAllData(data?.data.item);
    setSelectId(null);
    setSelectData(null);
  }, [data?.data.item, setAllData]);

        <table className="w-[85%] m-auto mb-7">
          <thead className="border-t border-t-gray-400 border-b border-b-gray-300 bg-gray-50">
            <tr>
              <th className="font-normal py-1 w-[20%]">상품 이미지</th>
              <th className="font-normal py-1">상품 정보</th>
              <th className="font-normal py-1 w-[20%]">선택</th>
            </tr>
          </thead>
          <tbody>
            {allData &&
              allData.map((v, i) => (
                <ModalSearchResult
                  key={i}
                  src={(v as Data).detailImages[0]}
                  title={(v as Data).name}
                  price={String((v as Data).price.toLocaleString())}
                  id={v._id}
                />
              ))}
          </tbody>
        </table>
        {isLoading && (
          <p className="text-center pb-5">데이터를 불러오는 중입니다</p>
        )}
        {pageNumber > 0 && dataLengthPage > 0 && (
          <QueryPagination length={allData ? dataLengthPage : 1} />
        )}

```

## 전체 상품 검색기능  
* 검색한 상품 있을 시 렌더링
* 상품 없을 시 데이터 없음 안내문구
* 아무것도 입력 하지 않을 시 다시 전체 데이터 페이지네이션 렌더링

```js
  const searchData = () => {
    return axiosBase.get(
      `/products?keyword=${searchRef.current && searchRef.current.value}`
    );
  };

  const getProducts = () => {
    return axiosBase.get(`/products?page=1&limit=10`);
  };

  const { mutate: totalRefetch } = useMutation(getProducts, {
    onMutate: () => {
      toast('초기화중..', {
        icon: '⭐',
        duration: 500,
      });
    },
    onSuccess: (total) => {
      setAllData(total?.data.item);
      setDataLength(total?.data.pagination.total);
      setPageNumber(1);
    },
  });

  const { refetch } = useQuery({
    queryKey: ['products'],
    queryFn: searchData,
    enabled: false,
    onSuccess: (data) => {
      setAllData(data?.data.item);
      setDataLength(data?.data.item.length);
      setPageNumber(0);
    },
  });

  const handleSearch = () => {
    if (searchRef.current && searchRef.current.value === '') {
      totalRefetch();
    } else {
      refetch();
    }
  };
```

## Qna 업로드
* 상품 선택 없을 시, 내용 입력하지 않을 시 안내메세지로 유효성 검사
* 필요한 데이터 객체 서버로 업로드
* 업로드 완료 시 해당 게시물로 이동

```js
     const handleRegistQna = async (e: React.FormEvent) => {
    e.preventDefault();

    if (!content) {
      toast('내용을 입력해주세요 :)', {
        icon: '⭐',
        duration: 2000,
      });
    } else if (!selectData) {
      toast('상품을 선택해주세요 :)', {
        icon: '⭐',
        duration: 2000,
      });
    } else if (selectData && selectId && titleRef.current) {
      const newQna = {
        title: titleRef.current.value,
        type: 'qna',
        content,
        product_id: selectId,
        extra: {
          attachFile: attachFile,
          product_name: selectData.name,
          product_image: selectData.detailImages[0],
        },
      };

      const response = await axiosInstance.post('/posts', newQna);

      if (response.data.ok === 1) {
        toast('업로드하였습니다 :)', {
          icon: '⭐',
          duration: 2000,
        });

        navigate(`/qna-detail/${response.data.item._id}`);
      }
    }
  };
```


