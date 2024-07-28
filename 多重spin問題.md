# 多重spinとは

```console
$ ros2 run fibonacci fibonacci_service_client_node
[INFO] [1722143804.867535584] [fibonacci_service_client_node]: Sending request
terminate called after throwing an instance of 'std::runtime_error'
  what():  Node '/fibonacci_service_client_node' has already been added to an executor.
[ros2run]: Aborted
```

`executor`内でノードの競合が発生する問題。

## 原因

コンポーネントライブラリから実行ファイルを生成する。

```CMakeLists.txt
rclcpp_components_register_node(${SRV_CLI_LIB}
  PLUGIN "fibonacci::FibonacciServiceClient"
  EXECUTABLE ${SRV_CLI_BIN}
)
```

この方法での生成は、`rclcpp::spin(<target-node>)`が実装されることとなる。  
また、この`ServiceClient`はレスポンス待ちで`rclcpp::spin_until_future_complete(<target-node>, <response>)`を行う。  

簡単に言うと、spinはROSCOREに「このノードのspinイベントをお願いします」というイベントを設定する。  
`rclcpp::spin_until_future_complete()`でイベントを登録しようとしたが、すでに`rclcpp::spin()`のイベントが同名ノードで登録されていたために競合の例外を発生させている。
