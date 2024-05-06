React chart JS is a wrapper of chartjs. Here is a simple code snipped to make a line chart using the components:

```
import {
  Chart as ChartJS,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement,
} from "chart.js";
import Demo from "./Demo";
import Tutorial from "./Tutorial";

ChartJS.register(LineElement, CategoryScale, LinearScale, PointElement);

function App() {
  const data = {
    labels: ["Apr 26", "Apr 27", "Apr 28", "Apr 29", "Apr 30", "Apr 31"],
    datasets: [
      {
        data: [5, 7, 3, 5, 8, 9],
        backgroundColor: "transparent",
        borderColor: "#000000",
        fill: true,
      },
      {
        data: [8, 5, 2, 5, 8, 9],
        backgroundColor: "transparent",
        borderColor: "#FF0000",
      },
    ],
  };

  const options = {};
  return (
    <>
      <div style={{ width: "500px", height: "500px" }}>
        <Line data={data} options={options} />
      </div>
    </>
  );
}

export default App;

```

This function outputs the following:


![image](https://github.com/Kevv55/Kevv55/assets/100497778/4e9964cd-4e31-4d42-904c-ae2e41793a53)
