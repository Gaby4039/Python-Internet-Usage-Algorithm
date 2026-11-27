# 🌐 Internet Usage Profile Classification Algorithm

A Python-based classification algorithm that identifies internet usage profiles by comparing new users with a predefined dataset of classified users using **Euclidean Distance**.

## 📌 Project Overview

This project was developed as part of a university programming assignment. Its purpose is to analyze the internet usage behavior of users connected to a university computer laboratory network and classify them according to their usage patterns.

The algorithm compares the network usage data of new users against a database of previously classified users. Based on the closest match, it assigns the corresponding usage profile.

## 🎯 Objective

Implement a classification system capable of identifying the most suitable internet usage profile for new users based on four network usage attributes:

- **Average Daily Download:** Amount of data downloaded per day (MB).
- **Average Daily Upload:** Amount of data uploaded per day (MB).
- **Average Simultaneous Connections:** Average number of simultaneous connections.
- **Average Daily Connection Time:** Average connection time per day (minutes).

## 🏷️ Usage Profiles

Users are classified into three categories according to their network consumption patterns:

| Profile | Classification | Description |
|:---:|---|---|
| **P1** | Light Usage | Basic browsing, occasional access, and few downloads. |
| **P2** | Moderate Usage | Streaming, video conferencing, and moderate connection time. |
| **P3** | Heavy Usage | Developers, gamers, and users who frequently handle large files. |

## 📊 Dataset

The algorithm uses a predefined dataset containing **20 users**, each with four numerical attributes and an associated classification label.

Each entry follows this structure:

```python
[download, upload, simultaneous_connections, connection_time, profile]
```

Example:

```python
[120, 10, 3, 250, 'P1']
```

The first four elements represent the user's network usage data, while the fifth element stores their previously assigned profile.

### New Users

The system also receives a list of users whose profiles have not yet been defined.

Each new user follows the same structure, but without a classification label:

```python
[download, upload, simultaneous_connections, connection_time]
```

The algorithm processes each new user individually and assigns a profile based on the closest match in the existing dataset.

## 🧠 Classification Method

The project implements a **1-Nearest Neighbor (1-NN)** classification approach.

The main idea is to compare a new user against every user in the classified dataset and identify the one with the smallest distance.

The new user then receives the same classification as their nearest neighbor.

### Euclidean Distance

To measure the similarity between two users, the algorithm calculates the Euclidean Distance between their numerical attributes.

The formula is:

\[
d(A,B)=\sqrt{\sum_{i=1}^{n}(A_i-B_i)^2}
\]

Where:

- \(d(A,B)\) is the distance between two users.
- \(A_i\) represents an attribute of the new user.
- \(B_i\) represents the corresponding attribute of a classified user.
- \(n\) is the number of numerical attributes (4).

**Important:** The classification label is not included in the distance calculation. Only the four numerical attributes are considered.

### Calculation Example

Consider the following new user:

```python
[230, 20, 5, 430]
```

And a previously classified user:

```python
[200, 25, 5, 400, 'P2']
```

The Euclidean Distance is calculated as follows:

\[
d=\sqrt{(230-200)^2+(20-25)^2+(5-5)^2+(430-400)^2}
\]

\[
d=\sqrt{900+25+0+900}
\]

\[
d=\sqrt{1825}\approx42.72
\]

The resulting distance is approximately **42.72**.

This calculation is repeated for every user in the dataset. The smallest distance identifies the nearest neighbor, whose classification is assigned to the new user.

## ⚙️ Algorithm Workflow

The classification process follows these steps:

1. **Load the dataset:** Access the list of 20 previously classified users.
2. **Load new users:** Retrieve the users who need to be classified.
3. **Process each new user:** Iterate through the list of unclassified users.
4. **Calculate distances:** Compare the current user against every entry in the dataset using Euclidean Distance.
5. **Find the nearest neighbor:** Keep track of the smallest distance found and its associated profile.
6. **Assign the classification:** Append the nearest neighbor's profile to the new user's data.
7. **Display the results:** Print the classified users.

## 🛠️ Implementation

The algorithm was implemented in **Python**, using basic programming structures to demonstrate the concepts covered in class.

### Technologies

- **Python 3**
- **Math module:** Used exclusively for the square root calculation through `math.sqrt()`.

### Programming Concepts

The implementation relies on manually developed logic rather than ready-made classification or statistical functions.

The main concepts applied include:

- **Arrays (Lists):** Store the dataset and new user information.
- **Nested Lists (Matrices):** Organize multiple users and their attributes.
- **For Loops:** Iterate through users and their numerical attributes.
- **Conditional Statements:** Compare distances and identify the nearest neighbor.
- **Functions and Mathematical Operations:** Calculate squared differences and Euclidean Distance.
- **Variable Updates:** Keep track of the smallest distance and its corresponding classification.

### Implementation Restrictions

To reinforce algorithmic reasoning and fundamental programming skills, the assignment established restrictions on the use of advanced structures, third-party libraries, and built-in aggregation or statistical functions.

The classification logic was therefore implemented manually, without relying on libraries such as NumPy, Pandas, or Scikit-learn, or built-in functions such as `sum()`, `min()`, and `sorted()`.

## 📋 Expected Output

After processing the five new users, the algorithm appends the assigned profile to each user's list.

The output follows this structure:

```python
[110, 9, 3, 220, 'P1']
[190, 17, 4, 380, 'P2']
[275, 36, 6, 540, 'P3']
[140, 13, 3, 300, 'P1']
[230, 20, 5, 430, 'P2']
```

*Note: The classifications above represent the expected results for the provided dataset.*

## 👥 Contributors

Developed by:

- **Arthur Colodel**
- **Gabrielly Pereira**
- **Giulia Sitoni**
- **Rafael Silva**

## 📚 Academic Context

This project was developed as part of a university programming assignment focused on structured problem-solving and computational logic.

Its main purpose is to apply fundamental programming concepts to a practical classification problem, demonstrating how mathematical distance calculations can be used to identify patterns and compare data.

---

**From raw network usage data to meaningful user profiles — one comparison at a time.**
