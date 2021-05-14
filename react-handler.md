http://203.255.24.98:7612/ 의 api를 잡아서,

 react로 시각화하기.

local에선 npm start로딩시간이 너무 길어서
codesandbox에서 일부만 test용으로 api화해서 로컬로 api화한후 사용함.

boxplot의 경우,
Chartjs를 활용함.
import BoxPlot from "./Test2"; 

<Switch>를 사용한 사용전환
<Route
              exact
              path="/BoxPlot"
              render={(props) => (
                <BoxPlot
                  value={filteredexpData} ./Test의 class ''BoxPlot''으로 data를 보내줘야함.
                  genename={filteredgeneData}
                  horname={filteredData}
                />
              )}
            />

## 어떤 데이터를 보내나?

  const [allData, setAllData] = useState([]);
useState에서 빈 어레이 만드는것을함.
setAllData([1,2,3,4,5])->하면
후에 console.log(allData)
->[1,2,3,4,5]
로 나온다.
axios로 api를 response함,.

useEffect(() => {
    axios("http://127.0.0.1:8000/FileData/")
      .then((response) => {
        setAllData(response.data.results);
}
요런느낌.

--- 여기서 잡은 api와
input의 value를
onclick에 결합된 handler함수에서 data를 filter한다.

   <Input type="button" value="validate input" onClick={handler} />,
input에서 입력받아서 onclick handler에서 parsing된 데이터를 보냄.

===handler example


  const handler= (event) => {
input에따라 value를 설정하는 방식이 다르다.
    let value = input;
    let result = [],
      result2 = [],
      exp = [],
      horname = [];
    result = value.map((item, index) =>
      geneData.filter((data) => {
        return data.search(item) != -1;
      })
    );
    result2 = value.map((item, index) => geneData.indexOf(item));
    exp = result2.map((dataon) =>
      expData.map((test) => {
        return test.Read_csv[dataon];
      })
    );
    horname = allData.map((test) => {
      return test.hormone_name;
    });

    // result = geneData.filter((data) => {

    // return data.search(value) != -1;
    //});

    setFilteredgeneData(result);
    setFilteredexpData(exp);
    setFilteredData(horname);
  };


array filter기능과 map이 많이 사용됨.

 setFilteredgeneData(result); -> filteredgeneData 
    setFilteredexpData(exp); -> filteredexpData
    setFilteredData(horname); ->filteredData
로 기록됨.

이후 위에서 말한대로
<BoxPlot
                  value={filteredexpData} ./Test의 class ''BoxPlot''으로 data를 보내줘야함.
                  genename={filteredgeneData}
                  horname={filteredData}
                />
로 하면
BoxPlot의 class에서,
this.props.value 이런식으로 접근할 수 있다.

함수 만들어서
chartjs의 dataset을 구현하면 끗!



