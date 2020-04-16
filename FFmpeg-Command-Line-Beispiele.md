Commands fuer hardwarebeschleunigtes Transcodieren:

Inputformat, welches Grafikkarte unterstuetzt, vorrausgesetzt (siehe https://developer.nvidia.com/ffmpeg)



Video -> H265, Audio -> Copy
```ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i source2.webm -c:v hevc_nvenc -c:a copy output.ts``

Video -> H265, Audio -> AAC 32k/s
```ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i source2.webm -c:v hevc_nvenc -c:a libfdk_aac -profile:a aac_he_v2 -b:a 32k output.ts```

Video -> H264, Audio -> Copy
```ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i source2.webm -c:v h264_nvenc output.ts```

Video -> H264, Audio -> AAC 32k/s
```ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i source2.webm -c:v h264_nvenc -c:a libfdk_aac -profile:a aac_he_v2 -b:a 32k output.ts```