# Frequently Asked Questions (常见问题)

## 1. **libzmq.so.5: cannot open shared object file: No such file or directory**

    echo /usr/local/lib > /etc/ld.so.conf.d/zeromq.conf
    ldconfig

    fs_cli> load mod_event_zeromq