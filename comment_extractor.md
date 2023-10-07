import os
from googleapiclient.discovery import build

# Replace 'YOUR_API_KEY' with your actual YouTube Data API key
API_KEY = 'AIzaSyAh5BgKi91o3yXLHH90DuBFtSKx3FXYmKI'

# Create a YouTube Data API client using the API key
youtube = build('youtube', 'v3', developerKey=API_KEY)

# Video ID of the YouTube video you want to get data for
video_id = 'idAhSEDN0Zk'

# Initialize variables to store comments
comments_data = []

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

# Print comments and their like counts
for idx, comment_info in enumerate(comments_data, start=1):
    comment = comment_info['comment']
    like_count = comment_info['like_count']
    print(f'{idx}. Comment: {comment}')
    print(f'   Likes: {like_count}')
    print()
