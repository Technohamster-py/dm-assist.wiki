# If you already have localization .qm file
You can download localization by community [here](https://github.com/Technohamster-py/dm-assist/issues/42)

Add localization file to `/translations` folder in the application folder and the new languages will be available in the settings the next time you open them.

# If you want to create your own localization
## Creating new translation file with CMake
The creation of a new localization is carried out according to the standard algorithm [Qt 6.9](https://doc.qt.io/qt-6/localization.html#using-cmake ).

Video tutorial [here](https://www.youtube.com/watch?v=xNIz78IPBu0 )

The application uses the cmake build system.

After creating translation files using lupdate, editing them for the desired language and compiling them all you need to do is
add .qm files to the `/translations` folder in the application folder and the new languages will be available in the settings the next time you open them.

## Editing existing translation files

You can edit one of .ts files in [translation folder](https://github.com/Technohamster-py/dm-assist/tree/master/translations) in source code. You can edit it manually by replacing words in `<translation>` node or you can use Qt Linguist to edit and compile files. After compiling .qm files via Qt Linguist or lrelease put new .qm file into `translation` folder in the application folder.

# Share your localization
Don't leave other people without a translation! Post it [here](https://github.com/Technohamster-py/dm-assist/issues/42) to enable others to use it too. 
