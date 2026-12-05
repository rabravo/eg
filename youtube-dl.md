# youtube-dl

download a video from YouTube

    youtube-dl URL


download audio only in best available format

    youtube-dl -x --audio-format best URL


download audio as mp3

    youtube-dl --extract-audio --audio-format mp3 URL


download audio in a specific format (aac, vorbis, mp3, m4a, opus, wav)

    youtube-dl -x --audio-format mp3 URL


list available formats for a video

    youtube-dl -F URL


download a specific format by ID

    youtube-dl -f FORMAT_ID URL

