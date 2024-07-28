# CMakeListsの項目について

## ament_export_targets

```CmakeLists
install(
  TARGETS ${LIB_NAME}
  # EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

ament_export_targets(
  export_${PROJECT_NAME}
)
```

この項目は、上記の`install`が無ければ以下のエラーになるので注意。

```console
$ colcon build --cmake-args -DCMAKE_BUILD_TYPE=Debug --packages-select fibonacci
Starting >>> fibonacci
--- stderr: fibonacci                         
CMake Error: INSTALL(EXPORT) given unknown export "export_fibonacci"
CMake Generate step failed.  Build files cannot be regenerated correctly.
---
Failed   <<< fibonacci [1.39s, exited with code 1]
                                
Summary: 0 packages finished [1.54s]
  1 package failed: fibonacci
  1 package had stderr output: fibonacci
```

## ament_target_dependencies
実行ファイルのコンパイルターゲットに依存パッケージの情報を追加する。  
ライブラリパス等をコンパイラに渡すために必要（TARGET_LINK_LIBRARIES等を呼ぶと同様）

```CMakeList.txt
ament_target_dependencies(${SRV_SRV_LIB}
  "rclcpp"
  "rclcpp_action"
  "rclcpp_components"
  "fibonacci_msg"
)

