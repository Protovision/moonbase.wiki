##### moonbase.storage.open( path, mode )
Opens a file _path_ that is relative to the location where moonbase can write personal files (Preferences and save games, etc.). _mode_ is a string representing how to open the file according to the standard C fopen function.

##### moonbase.storage.remove( path )
Removes a file _path_ that is relative to the location where moonbase can write personal files (Preferences and save games, etc.)

##### moonbase.storage.rename( oldpath, newpath )
Renames the file _oldpath_ to _newpath_. Both files are relative to the location where moonbase can write personal files (Preferences and save games, etc.)