o create a public link, set `share=True` in `launch()`.
Traceback (most recent call last):
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/pdf2image/pdf2image.py", line 581, in pdfinfo_from_path
    proc = Popen(command, env=env, stdout=PIPE, stderr=PIPE)
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/subprocess.py", line 971, in __init__
    self._execute_child(args, executable, preexec_fn, close_fds,
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/subprocess.py", line 1863, in _execute_child
    raise child_exception_type(errno_num, err_msg, err_filename)
FileNotFoundError: [Errno 2] No such file or directory: 'pdfinfo'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/gradio/queueing.py", line 625, in process_events
    response = await route_utils.call_process_api(
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/gradio/route_utils.py", line 322, in call_process_api
    output = await app.get_blocks().process_api(
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/gradio/blocks.py", line 2137, in process_api
    result = await self.call_function(
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/gradio/blocks.py", line 1663, in call_function
    prediction = await anyio.to_thread.run_sync(  # type: ignore
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/anyio/to_thread.py", line 56, in run_sync
    return await get_async_backend().run_sync_in_worker_thread(
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/anyio/_backends/_asyncio.py", line 2470, in run_sync_in_worker_thread
    return await future
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/anyio/_backends/_asyncio.py", line 967, in run
    result = context.run(func, *args)
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/gradio/utils.py", line 890, in wrapper
    response = f(*args, **kwargs)
  File "/home/ubuntu/project/monkeyOcr/MonkeyOCR-main/demo/demo_gradio.py", line 256, in load_file
    pages = convert_from_path(file, dpi=150)
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/pdf2image/pdf2image.py", line 127, in convert_from_path
    page_count = pdfinfo_from_path(
  File "/home/ubuntu/anaconda3/envs/MonkeyOCR/lib/python3.10/site-packages/pdf2image/pdf2image.py", line 607, in pdfinfo_from_path
    raise PDFInfoNotInstalledError(
pdf2image.exceptions.PDFInfoNotInstalledError: Unable to get page count. Is poppler installed and in PATH?

你遇到的错误是因为缺少 poppler 库，这是一个处理 PDF 文件的工具集，pdf2image 库依赖它来将 PDF 转换为图像。错误信息显示系统找不到 pdfinfo 命令，这是 poppler 库的一部分。
**## **

### sudo apt-get install poppler-utils
