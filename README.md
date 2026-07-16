<img width="2500" height="2000" alt="img_query_3" src="https://github.com/user-attachments/assets/4f648250-7dcc-4605-9539-ac82094aa24c" />
<img width="2500" height="2000" alt="img_query_2" src="https://github.com/user-attachments/assets/221a8572-48eb-4383-b426-73c471c42b21" />
<img width="2500" height="2000" alt="img_query_1" src="https://github.com/user-attachments/assets/dc7019c6-c7f2-41cf-8cf8-52aec04d2a5e" />
This project consists of applying a traditional computer vision approach for detecting
objects without relying on modern deep-learning techniques. The developed algorithm
focuses on feature matching to find and locate objects across multiple query images,
using only one reference image that contains four target objects referred as “train image”.
Key points are first detected using SIFT, matched using FLANN, and then filtered with
RANSAC to remove incorrect matches. A homography is estimated from these matches
and used to project the reference object’s bounding box onto each query image. The
detection output is visualised by showing the projected boundaries together with the
inlier feature points.
The results show that the method can successfully detect the objects in three query
images of increasing difficulty while meeting the project limitations. The findings
demonstrate that homography-based detection works well for objects that are flat or
nearly flat, but the method becomes less reliable when there are large changes in
viewpoint, lighting, occlusion, or when the object has weak visual features.
