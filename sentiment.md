import os
from googleapiclient.discovery import build
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer

# Replace 'YOUR_API_KEY' with your actual YouTube Data API key
API_KEY = 'AIzaSyDARlBwA1CisMJZ0FCZw87V3QGvrpm7wBc'

# Create a YouTube Data API client using the API key
youtube = build('youtube', 'v3', developerKey=API_KEY)

# Video ID of the YouTube video you want to get data for
video_id = 'nMRmGhnin7o'

# Initialize variables to store comments
comments_data = []

# Import SentimentIntensityAnalyzer class and define sentiment_scores function
def sentiment_scores(sentence):
    sid_obj = SentimentIntensityAnalyzer()
    sentiment_dict = sid_obj.polarity_scores(sentence)
    return sentiment_dict

# Retrieve all comments for the video
next_page_token = None

while True:
    comments_response = youtube.commentThreads().list(
        part='snippet',
        videoId=video_id,
        maxResults=100,
        pageToken=next_page_token
    ).execute()

    # Extract comments and their respective like counts
    for item in comments_response['items']:
        comment = item['snippet']['topLevelComment']['snippet']['textDisplay']
        like_count = item['snippet']['topLevelComment']['snippet']['likeCount']
        comments_data.append({'comment': comment, 'like_count': like_count})

    # Check if there are more pages of comments
    next_page_token = comments_response.get('nextPageToken')

    if not next_page_token:
        break

# Print comments and their like counts along with sentiment percentages
total_likes = 0
positive_comments = 0
negative_comments = 0
neutral_comments = 0

for idx, comment_info in enumerate(comments_data, start=1):
    comment = comment_info['comment']
    like_count = comment_info['like_count']
    sentiment_dict = sentiment_scores(comment)
    total_likes += like_count

    # Analyze sentiment and count comments by sentiment
    if sentiment_dict['compound'] >= 0.05:
        sentiment = "Positive"
        positive_comments += 1
    elif sentiment_dict['compound'] <= -0.05:
        sentiment = "Negative"
        negative_comments += 1
    else:
        sentiment = "Neutral"
        neutral_comments += 1

    print(f'{idx}. Comment: {comment}')
    print(f'   Likes: {like_count}')
    print(f'   Sentiment: {sentiment}')
    print()

# Calculate sentiment percentages
total_comments = len(comments_data)
positive_percentage = (positive_comments / total_comments) * 100
negative_percentage = (negative_comments / total_comments) * 100
neutral_percentage = (neutral_comments / total_comments) * 100

# Display overall sentiment percentages
print(f'Total Comments: {total_comments}')
print(f'Total Likes: {total_likes}')
print(f'Positive Comments: {positive_comments} ({positive_percentage:.2f}%)')
print(f'Negative Comments: {negative_comments} ({negative_percentage:.2f}%)')
print(f'Neutral Comments: {neutral_comments} ({neutral_percentage:.2f}%)')
