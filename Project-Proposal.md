Project Proposal Documentation:

Project Title: “Development-of-Image-Recommendation-Filtering-Algorithm”
Team Members: Simon Park; Spencer Reynolds; Shadmn Minir; Jiyoon Chung; Arman Bhuiyan; Deepak Putchakayala, Hikaru Sugimori

Data Set: Briefly describe data set that you are going to use. You should have access to this data set, rather than promising to collect data.

Flickr, one of the world's largest photography social media sites, hosts several billion images posted by photo enthusiasts. These images are viewed, commented upon, and favorited by fellow photographers and image critics. We intend to use Flickr's publicly available API to collect images, along with metadata and additional information including number of views, number of favorites, written user comments, and both user-created and machine-generated tags. We have already begun building a scraper that is capable of easily collecting and storing this information in JSON format.

Images must be queried via search with tags, and as of January 28th, 2020, there are 373,506 images that are tagged with the word "restaurant", and several thousand more that are tagged with similar words, including "Cafe", "Bar", "Bakery", "Food", "Dinner" and more. We will begin by extracting as many of these images as possible, and supplementing with other key words.

The key to using this data set over others is the additional information - specifically the comments, views, and likes/favorites - which will give us additional information to feed our ML algorithm. We can potentially do NLP on the comments, use likes for collaborative filtering, and more. 

Project Idea: Describe what you want to achieve. What Machine Learning tools are you going to use? How is the data set going to help you answer your question?

The key objective in this project is to understand the determining factors customers value when looking at pictures, particularly when it comes to restaurant selection. This idea stemmed from a start-up idea that a team member is working on outside of class, with the ultimate goal to develop an app that recommends restaurants to groups of consumers based on their mutual and distinct interests. With the app’s purpose being to provide a suggestion, the team believes there are distinct values that consumers put on the visual representation of the restaurant, whether it be pictures of food, décor, or social interactions.

Utilizing the training dataset of rated pictures from Flickr, the team will focus on Machine Learning tools that group characteristics and assist in providing recommendations based on data-determined critical variables. The Flickr dataset includes a variety of information on the images along with the images themselves. To begin, the team will need to vectorize the images, so they can be leveraged in the machine learning algorithms. Specific techniques valuable to the task will include clustering, a tool that helps conclude the most prominent qualities in popular photos, and regression trees, which can help identify the order and importance of variables with respect to each other. The team will also utilize collaborative filtering to properly break the data down into readable matrices and similarity tools to best recommend the most appealing photos for the restaurant app. KNN and cross validation analysis may also play a role in the project, as the team may look to minimize error while maintaining a balance between the influences of bias and variance in the data. As the class progresses, there are perhaps other tools that may prove useful to introduce to the project in order to improve the final recommendations. 

In the end, the training dataset will assist the team in building an image recommendation system. This model will then be applied within the startup, thus allowing them to have only the best images shown to their customer base for the restaurants they are recommending.
