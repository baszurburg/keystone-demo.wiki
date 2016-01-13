## d-pac/restful-keystone

When using a windows machine you need to change the path.join to return windows path file separator "\ instead of url based separator "/".

adjust in node-modules "lib/utils/exposeLists.js" and add this line "entry = entry.replace( /\\/g, '/' );" below the creation of the variable 'entry'.