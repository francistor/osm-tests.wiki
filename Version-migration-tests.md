## Add Keyword for retrieving management ns_id by Network Service Name

In ns_lib.robot

```
Get Ns Id
    [Arguments]   ${ns_name}

    Should Not Be Empty   ${ns_name}
    ${rc}   ${stdout}=   Run and Return RC and Output   osm ns-list | grep ${ns_name} | awk '{print $4}' 2>&1
    log   ${stdout}
    Should Be Equal As Integers   ${rc}   ${success_return_code}
    [Return]   ${stdout}
```

## Tag tests with `prepare`, `verify` and `cleanup`