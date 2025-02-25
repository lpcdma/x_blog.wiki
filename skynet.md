### mongodb
```
apt install libssl-dev
wget https://github.com/mongodb/mongo-c-driver/releases/download/1.30.0/mongo-c-driver-1.30.0.tar.gz
cmake .. -DCMAKE_INSTALL_PREFIX=/tmp/local
$(LUA_CLIB_PATH)/mongo.so : 3rd/lua-mongo/bson.c 3rd/lua-mongo/bsontype.c 3rd/lua-mongo/bulkoperation.c 3rd/lua-mongo/client.c 3rd/lua-mongo/collection.c 3rd/lua-mongo/cursor.c 3rd/lua-mongo/database.c 3rd/lua-mongo/flags.c 3rd/lua-mongo/gridfs.c 3rd/lua-mongo/gridfsfile.c 3rd/lua-mongo/gridfsfilelist.c 3rd/lua-mongo/main.c 3rd/lua-mongo/objectid.c 3rd/lua-mongo/readprefs.c 3rd/lua-mongo/util.c | $(LUA_CLIB_PATH)
	$(CC) $(CFLAGS) $(SHARED) -Iskynet-src -I3rd/lua-mongo -I/tmp/local/include/libmongoc-1.0 -I/tmp/local/include/libbson-1.0 $^ -L/tmp/local/lib -lmongoc-static-1.0 -lbson-static-1.0 -lsasl2 -lssl -lcrypto -lz -lresolv -lsnappy -lzstd -o $@

//替换内存管理函数
bson_mem_vtable_t vtable = {.malloc = skynet_malloc,
                               .calloc = skynet_calloc,
                               .realloc = skynet_realloc,
                               .free = skynet_free,
                               .aligned_alloc = skynet_aligned_alloc,
                               .padding = {0}};
bson_mem_set_vtable (&vtable);
```