## Export
py export.py --weights cv4control_v5n.pt --include onnx --device 0 --dynamic \
deepstream-app -c deepstream_app_config.txt
