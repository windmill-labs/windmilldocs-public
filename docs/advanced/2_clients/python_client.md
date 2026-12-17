---
description: How do I use the Windmill Python client to interact with resources and run scripts?
---

# Python client

The Python client library for Windmill provides a convenient way to interact with the Windmill platform using Python. This client provides a set of functions and utilities to access Windmill resources and perform various operations.

The Python Windmill SDK can be found at https://app.windmill.dev/pydocs/wmill.html

## Installation

To use the Python client library, you need to install the `wmill` package via pip:

```bash
pip install wmill
```

## Usage

The Python client provides several functions that you can use to interact with the Windmill platform. Here's an example of how to use the client to get a resource from Windmill:

```python
import wmill

def main():
    # Get a resource
    db_config = wmill.get_resource('u/user/db_config')

    # Get a variable
    api_key = wmill.get_variable('u/user/api_key')

    # Run a script asynchronously
    job_id = wmill.run_script_by_path_async('f/scripts/process_data', args={'input': 'value'})

    # Run a script synchronously and get result
    result = wmill.run_script_by_path('f/scripts/calculate', args={'x': 10, 'y': 20})
```

## API reference

For detailed API documentation including all available methods, parameters, and return types, see the [Python SDK documentation](https://app.windmill.dev/pydocs/wmill.html).

### Core functions

The client provides both module-level convenience functions and a `Windmill` class for advanced usage:

#### Module-level functions

- `get_resource(path)` - Get a resource from Windmill
- `get_variable(path)` - Get a variable value
- `set_variable(path, value)` - Set a variable value
- `run_script_by_path(path, args)` - Run a script synchronously by path
- `run_script_by_hash(hash_, args)` - Run a script synchronously by hash
- `run_script_by_path_async(path, args, retry=None)` - Run a script asynchronously by path
- `run_script_by_hash_async(hash_, args, retry=None)` - Run a script asynchronously by hash
- `run_flow_async(path, args)` - Run a flow asynchronously
- `test_flow(path, args, steps)` - Run a deployed flow with some steps mocked or replaced by functions of the calling script, and return its result (`test_flow_async` returns the job id). See [Test a deployed flow from a script](../../flows/18_test_flows.mdx#test-a-deployed-flow-from-a-script)
- `get_result(job_id)` - Get the result of a completed job
- `cancel_job(job_id, reason=None)` - Cancel a queued or running job
- `worker_is_draining(job_id=None)` - Whether the worker running the job is [shutting down](../../core_concepts/20_jobs/index.mdx#detect-a-worker-shutdown-from-a-job)
- `get_ai_settings_connection(provider)` - Keyword arguments for the `openai` or `anthropic` client to [call the models of the workspace AI settings](#call-a-model-through-the-workspace-ai-settings)
- `get_state()` - Get the script's state
- `set_state(value)` - Set the script's state

`retry` is a [retry policy](../../core_concepts/20_jobs/index.mdx#retry-a-script-run) that re-runs the script when it fails:

```python
job_id = wmill.run_script_by_path_async(
    'f/scripts/send',
    args={'to': 'ops'},
    retry={'exponential': {'attempts': 3, 'multiplier': 1, 'seconds': 2}},  # or {'constant': {'attempts': 3, 'seconds': 10}}
)
```

#### Windmill class

For advanced usage, you can instantiate the `Windmill` class directly:

```python
from wmill import Windmill

client = Windmill(
    base_url='http://localhost:8000',
    token='your_token',
    workspace='your_workspace'
)

# Use client methods
result = client.get_resource('u/user/resource')
```

## S3 integration

The client includes helpers for working with S3-compatible storage:

```python
import wmill
from wmill import S3Object

# Load a file from S3
s3_obj = S3Object(s3='path/to/file.txt')
content = wmill.load_s3_file(s3_obj)

# Write a file to S3
file_content = b'Hello Windmill!'
wmill.write_s3_file(s3_obj, file_content)

# Strings are accepted as s3:// URIs: s3:///<key> targets the default
# workspace storage, s3://<storage>/<key> a secondary storage
content = wmill.load_s3_file('s3:///path/to/file.txt')
```

String parameters must be `s3://` URIs. Since client version 1.748.0, any other string (e.g. `'path/to/file.txt'`) raises a `ValueError` instead of silently uploading under an auto-generated key. To get an auto-generated key on purpose, pass `None` as the S3 object. See [Object storage in Windmill](../../core_concepts/38_object_storage_in_windmill/index.mdx#read-a-file-from-s3-or-object-storage-within-a-script) for details.

### S3 client connection settings

Called without a resource path from a job, `wmill.boto3_connection_settings()`, `wmill.polars_connection_settings()` and `wmill.duckdb_connection_settings()` connect to an S3 [workspace storage](../../core_concepts/38_object_storage_in_windmill/index.mdx#workspace-object-storage) through the [S3 proxy](../../core_concepts/38_object_storage_in_windmill/index.mdx#s3-proxy), so its [permission rules](../../core_concepts/38_object_storage_in_windmill/index.mdx#resources-permissions) apply, and members without access to the storage resource can still use them.
Keep addressing objects with the storage's own bucket, exposed as `s3_bucket` on the DuckDB and Polars settings.

The proxy only serves objects in that bucket: presigned URLs, other buckets and bucket-level APIs such as `list_buckets` need raw credentials.
The helpers return raw credentials when you pass a resource path (e.g. `wmill.boto3_connection_settings("u/admin/my_s3")`), use a personal token instead of a job token, use Azure Blob or Google Cloud Storage, or run on a server without the proxy support.

## Call a model through the workspace AI settings

`get_ai_settings_connection(provider)` returns the keyword arguments for the `openai` or `anthropic` client, so a script calls the models enabled in the [workspace AI settings](../../core_concepts/22_ai_generation/index.mdx#workspace-models-in-scripts):

```python
import wmill
from openai import OpenAI

def main():
    openai = OpenAI(**wmill.get_ai_settings_connection("openai"))
    res = openai.chat.completions.create(
        model="gpt-6.1-sol", messages=[{"role": "user", "content": "Hello"}]
    )
    return res.choices[0].message.content
```

The client to build depends on the provider:

```python
import wmill

# OpenAI SDK
from openai import OpenAI
OpenAI(**wmill.get_ai_settings_connection("openai"))  # also "mistral", "deepseek", "groq"...

# Anthropic SDK
from anthropic import Anthropic
Anthropic(**wmill.get_ai_settings_connection("anthropic"))
Anthropic(**wmill.get_ai_settings_connection("azure_foundry", library="anthropic"))  # Claude on Azure AI Foundry
```

## Notes

- The Python client automatically uses the `WM_TOKEN` environment variable for authentication when running inside Windmill
- Read requests (such as `get_variable`, `get_resource` and job status or results) that get a 429, 502, 503 or 504 response are retried up to 3 times, 1s, 2s and 4s apart, or after the server's `Retry-After` delay, with at most 15 seconds of waiting per request.
  Other statuses and write requests are not retried.
  When calling `Windmill.get` directly, pass `retry_transient=False` to disable the retries or `retry_budget=<seconds>` to wait less.
- The client is not thread or multi-processing safe. When using multithreading or multiprocessing, create a separate client instance per thread/process using `wmill.Windmill()`
- For complete API reference with all methods and parameters, see the [Python SDK documentation](https://app.windmill.dev/pydocs/wmill.html)
