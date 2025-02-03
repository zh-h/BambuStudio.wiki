## Issue
https://github.com/bambulab/BambuStudio/issues/4658
## Solution concept flow
```
                                                           ┌───────────────────────────────────────────┐
                                                           │                                           │
                      ┌────────────────────────┐           │────────────────────────────────────┐      │
                      │                        │           │                                    │      │
                      │                        │           │                                    │      │
                      │                        │load&invoke│                                    │      │
          ┌───────────│─ BambuStudio(x_arch) ──│───────────│─>network_plugin_bridge.so(x_arch)  │      │
          │           │         │              │ replace   │              │                     │      │
          │ download  │         │              │     ^     │              │                     │      │
┌───────────────────┐ └────────────────────────┘     │     │────────────────────────────────────┘      │
│         │         │           X                    │     │              │                            │
│         v         │           │                    │     │      GRPC    │ subprocess                 │
│     BambuServer   │    origin X────────────────────┘     │              │                            │
│         ^         │           │                          │      invoke  │ box64 translate            │
└───────────────────┘           X                          │              │                            │
          │ api invoke┌─────────────────────────┐          │  ┌─────────────────────────────┐          │
          │           │         │               │          │  │           │                 │          │
          │           │         v               │          │  │           v                 │          │
          └───────────│─ network_plugin.so(x86)<│──────────│──│network_plugin_bridge(x86)   │          │
                      │                         │  invoke  │  │                             │          │
                      │                         │          │  │                             │          │
                      │                         │          │  │                             │          │
                      └─────────────────────────┘          │  └─────────────────────────────┘          │
                                                           │                                    add on │
                                                           └───────────────────────────────────────────┘
```
## Config
1. plugin folder
```
x@7700X [ plugins ] $ tree
.
├── backup
│   ├── libbambu_networking.so
│   ├── libBambuSource.so
│   └── liblive555.so
├── libbambu_networking.so
├── libBambuSource.so
└── liblive555.so

2 directories, 6 files
x@7700X [ plugins ] $ pwd
/home/x/.config/BambuStudioInternal/plugins
```

2. config code
```c++
/**
 void GUI_App::init_app_config()
*/
    if (data_dir().empty()) {
        #ifndef __linux__
            std::string data_dir = wxStandardPaths::Get().GetUserDataDir().ToUTF8().data();
        #else
            // Since version 2.3, config dir on Linux is in ${XDG_CONFIG_HOME}.
            // https://github.com/prusa3d/PrusaSlicer/issues/2911
            wxString dir;
            if (! wxGetEnv(wxS("XDG_CONFIG_HOME"), &dir) || dir.empty() )
                dir = wxFileName::GetHomeDir() + wxS("/.config");
            std::string data_dir = (dir + "/" + GetAppName()).ToUTF8().data();
        #endif
#if BBL_INTERNAL_TESTING
            data_dir += BBL_INTERNAL_TESTING == 1 ? "Internal" : "Beta";
#endif
            //BBS create folder if not exists
            boost::filesystem::path data_dir_path(data_dir);
            if (!boost::filesystem::exists(data_dir_path))
                boost::filesystem::create_directory(data_dir_path);
            set_data_dir(data_dir);
#if defined(__WINDOWS__)
            // Change current dirtory of application
            _chdir(encode_path((data_dir + "/log").c_str()).c_str());
#else
            chdir(encode_path((data_dir + "/log").c_str()).c_str());
#endif
    } else {
        m_datadir_redefined = true;
    }
```