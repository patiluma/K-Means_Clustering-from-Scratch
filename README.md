# K-Means Clustering Algorithm from Scratch

This project implements K-Means Clustering from scratch using Python and NumPy, without using machine learning libraries such as scikit-learn.

The purpose of this project is to understand how unsupervised learning algorithms group similar data points together and how centroid-based clustering works.

## **Overview**

K-Means is an unsupervised machine learning algorithm used to group similar data points into clusters. Unlike supervised learning algorithms, K-Means does not require labeled data.

The algorithm divides the dataset into k clusters where each cluster is represented by its centroid (center point

The goal of K-Means is to minimize the distance between data points and their assigned cluster centroids.

The algorithm works as follows:

1. Choose the number of clusters k
2. Randomly initialize k centroids
3. Assign each data point to the nearest centroid
4. Update the centroid by computing the mean of all points assigned to it
5. Repeat until centroids stop changing or maximum iterations are reached

## **Distance Calculation**

This implementation uses Euclidean Distance to measure how close a data point is to a centroid.

Euclidean Distance formula:

d = √∑(x₁ − x₂)²

Where:
- x₁ = data point
- x₂ = centroid
- d = distance between the point and centroid

The algorithm assigns each point to the cluster with the nearest centroid.

## **Centroid Update**

After assigning points to clusters, the centroid position is updated by taking the mean of all points within that cluster.

New centroid formula:

centroid = mean(all points in cluster)

This step moves the centroid to the center of its assigned points, improving cluster grouping.

## **Advantages of K-Means Clustering**
- Simple and easy to implement
- Computationally efficient
- Works well for large datasets
- Effective when clusters are clearly separated
- Widely used for exploratory data analysis

## **Disadvantages**
- Requires specifying the number of clusters (k)
- Sensitive to initial centroid placement
- Can struggle with clusters of different shapes or densities
- Sensitive to outliers
