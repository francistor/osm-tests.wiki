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

And add this keyword, typically before "Get Vnf Id", which requires the ns_id

```
Get Ns Id
    [Tags]   verify
    ${id}=   Get Ns Id   ${ns_name}
    Set Suite Variable   ${ns_id}   ${id}
```

The output to ns_id in the keyword instantiating the service under test can be deleted (comment in the following snippet)

```
Instantiate Scaling Network Service
    [Tags]   prepare
    ${id}=  Create Network Service  ${nsd_name}  %{VIM_TARGET}  ${ns_name}  ${ns_config}  ${publickey}
    # Set Suite Variable  ${ns_id}  ${id}
```