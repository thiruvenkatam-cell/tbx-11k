Dataset **TBX11K** can be downloaded in [Supervisely format](https://developer.supervisely.com/api-references/supervisely-annotation-json-format):

 [Download](https://assets.supervisely.com/remote/eyJsaW5rIjogInMzOi8vc3VwZXJ2aXNlbHktZGF0YXNldHMvMjA2MV9UQlgxMUsvdGJ4MTFrLURhdGFzZXROaW5qYS50YXIiLCAic2lnIjogInRld05hYnlMM3lTK2tFUmI3S3ZkaEEwL3ZkVWtTa1FBc0lka25QTCs4K289In0=?response-content-disposition=attachment%3B%20filename%3D%22tbx11k-DatasetNinja.tar%22)

As an alternative, it can be downloaded with *dataset-tools* package:
``` bash
pip install --upgrade dataset-tools
```

... using following python code:
``` python
import dataset_tools as dtools

dtools.download(dataset='TBX11K', dst_dir='~/dataset-ninja/')
```
Make sure not to overlook the [python code example](https://developer.supervisely.com/getting-started/python-sdk-tutorials/iterate-over-a-local-project) available on the Supervisely Developer Portal. It will give you a clear idea of how to effortlessly work with the downloaded dataset.

