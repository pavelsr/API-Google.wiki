## 1) Enable Mojo::UserAgent debug

```export MOJO_USERAGENT_DEBUG=1```

## 2) Check minified strings 

If your build failed with strings like ``Can't use an undefined value as a HASH reference at blib/lib/API/Google/GCal.pm line 85`` you can easily check this line 85

```sed -n '84,86p' < blib/lib/API/Google/GCal.pm```

## 3) ``dzil build`` is ok, but ``dzil install`` isn't ok

Most like you have some test scripts inside of root which comes to your release

Don't forget to add them into ``[GatherDir]``
 