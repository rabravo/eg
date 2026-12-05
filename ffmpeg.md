# ffmpeg

convert a video file (copy streams, change container)

    ffmpeg -i input.MOD -vcodec copy -acodec copy output.mp4


cut first 8 seconds of a video

    ffmpeg -ss 0 -t 00:00:08 -i input.mp4 -c copy output.mp4


speed up video 2x (video and audio)

    ffmpeg -i input.mkv -filter_complex "[0:v]setpts=0.5*PTS[v];[0:a]atempo=2.0[a]" -map "[v]" -map "[a]" output.mkv


resize an image

    ffmpeg -i input.png -vf scale=135:135 output.png


extract audio as mp3

    ffmpeg -i input.mp4 -vn -c:a libmp3lame -q:a 2 output.mp3


show file info without converting

    ffmpeg -i input.mp4

