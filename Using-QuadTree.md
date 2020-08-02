We are using quad-trees for storing and accessing all the data in memory for faster retrieval and without additional costs.

Please refer to the [blog written by our Team Leader Prashant Sengar for technical details](http://prashants.in/blog/quadtrees-usage-why-what-how-python-code/)

Below we explain WHY are we using quadtrees and how are they beneficial.

## 1. Access Speed
Since the quadtree is in the memory of the API program, there is absolutely no wait for any other additional call. It is as fast as any other function call.

## 2. Time complexity
The reason why we love quadtrees is that the time complexity for finding a point is `O(logN)`. It is as fast as anything could be

## 3. Doubling
When we search for police personnel and hospitals, we search for all such points in a fixed radius. In case we do not find any help in that radius, we double the radius and search there. All of this at the same time complexity and no additional costs.

## 4. Area covered and modularity
The quadtree works for the area defined for it. Right now, we defined the area of the whole country. Anyone outside the country won't be added to our quadtree. 
The modularity lies in the fact that we can just deploy it for a particular city and it will work for that. 