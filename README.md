# 🤖 Robot Multi-Room Delivery

A simple web-based simulation where a robot navigates through multiple rooms using the **A*** pathfinding algorithm to deliver items efficiently.

## 📌 Features

* Select a **start position**
* Select **multiple destination points**
* Uses **A*** algorithm for shortest path
* Automatically visits **nearest destination first**
* Smooth **robot animation**
* Visual grid with:

  * Corridors
  * Rooms
  * Doors
  * Walls

## 🧠 How It Works

* The grid represents a building layout.
* The robot:

  1. Starts from the selected point
  2. Finds the nearest destination using **Manhattan distance**
  3. Uses **A*** to compute the shortest path
  4. Repeats until all destinations are covered

## 🎮 Controls

* **Select Start** → Choose robot starting point
* **Select Destinations** → Add multiple delivery points
* **Start Delivery** → Begin simulation
* **Clear Destinations** → Reset destinations

## 🗺️ Grid Legend

| Color  | Meaning     |
| ------ | ----------- |
| Dark   | Wall        |
| Light  | Corridor    |
| Blue   | Room        |
| Yellow | Door        |
| Green  | Start       |
| Red    | Destination |
| Orange | Robot       |

## 🚀 How to Run

1. Save the file as `index.html`
2. Open it in any browser
3. Start interacting with the grid

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript (Canvas API)

## 📈 Future Improvements

* Add obstacles dynamically
* Improve path optimization (TSP approach)
* Add delivery time calculation
* Allow diagonal movement
* UI enhancements

## 📷 Preview
## 📸 Demo
> ![App Screenshot](assets/img1.png)
> ![App Screenshot](assets/img2.png)
> ![App Screenshot](assets/img3.png)
> ![App Screenshot](assets/img4.png)

