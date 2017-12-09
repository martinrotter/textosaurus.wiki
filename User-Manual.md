This is the user manual for Textilosaurus. You can find here complete overview of its features.
* [UI](#ui)
  - [UI Customizations](#uicustom)
  - [Dockable Sidebars](#sidebars)
* [Text Editor Component](#editor)
* [Miscellaneous](#misc)
***
UI<a name="ui"></a>
===================
Textilosaurus is based on Qt and Scintilla, you can find some interesting tips in Scintilla [documentation](http://www.scintilla.org/ScintillaDoc.html). Note that the documentation is rather technical is primarily good for potential Textilosaurus contributors.

![Main Window](images/window.png "Main Window")

Textilosaurus is a desktop application. It does not use [MDI](https://en.wikipedia.org/wiki/Multiple_document_interface), but relies on tab panels instead. Each opened text file lies in its own text editor tab.

The main goal of Textilosaurus is to be **simple**, including its GUI. That does not mean Textilousaurus does not offer advanced features.

UI Customizations<a name="uicustom"></a>
----------------------------------------
UI of Textilosaurus can be customized to some extent. You can hide various UI element, see menu `View → UI Elements` for more specific information. Textilosaurus UI can be simplified this way, so that none of its extra UI elements are visible.

![Simple Main Window](images/window-bare.png "Simple Main Window")

Main window of Textilosaurus remembers its size/position forever. Also proportions of its inner widgets (for example dock sidebars) is preserved.

Dockable Sidebars<a name="sidebars"></a>
----------------------------------------

Textilosaurus offers dockable subcontrols (aka dock widgets or dock sidebars) with specific functionality. Dock sidebars can be docked to any side of main window or hidden. If dock sidebar is hidden on application startup, then its functionality is not loaded, it loads when sidebar becomes visible for the first time (lazy loading), which ensures fast Textilosaurus startups.

### "Output" sidebar
This sidebar can display textual output of Textilosaurus external tools. For example, when your run tool "Upload to pastebin", then the URL of your uploaded paste will be display in Output sidebar.

![Output Sidebar](images/output-tool.png "Output Sidebar")

### "Filesystem" sidebar
This sidebar allows you to browser your filesystem and open any file with double-click.

![Filesystem Sidebar](images/fs-tool.png "Filesystem Sidebar")

You can also mark any selected file as your "favorite file" and Filesystem sidebar will move it into "Favorites list" which is persistent and allows you to open some of your files fast.

Note that **settings if Filesystem sidebar are completely portable** (as are all Textilosaurus settings) so that you can add some favorite file from Linux filesystem and then you the same settings on your Windows machine and add favorite files there too. Textilosaurus won't discard currently unavailable files from your favorites list.

Text Editor Component<a name="editor"></a>
==========================================

Miscellaneous<a name="misc"></a>
================================
