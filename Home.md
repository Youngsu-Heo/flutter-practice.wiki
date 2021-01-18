References
- https://pub.dev/packages/flutter_ffmpeg
- https://flutter.dev/docs/cookbook
- https://flutter.dev/docs/resources/bootstrap-into-dart

edit Podfile and add below code before `target 'Runner' do`

```
# "fork" of method flutter_install_ios_plugin_pods (in fluttertools podhelpers.rb) to get lts version of ffmpeg
def flutter_install_ios_plugin_pods(ios_application_path = nil)
  # defined_in_file is set by CocoaPods and is a Pathname to the Podfile.
  ios_application_path ||= File.dirname(defined_in_file.realpath) if self.respond_to?(:defined_in_file)
  raise 'Could not find iOS application path' unless ios_application_path

  # Prepare symlinks folder. We use symlinks to avoid having Podfile.lock
  # referring to absolute paths on developers' machines.

  symlink_dir = File.expand_path('.symlinks', ios_application_path)
  system('rm', '-rf', symlink_dir) # Avoid the complication of dependencies like FileUtils.

  symlink_plugins_dir = File.expand_path('plugins', symlink_dir)
  system('mkdir', '-p', symlink_plugins_dir)

  plugins_file = File.join(ios_application_path, '..', '.flutter-plugins-dependencies')
  plugin_pods = flutter_parse_plugins_file(plugins_file)
  plugin_pods.each do |plugin_hash|
    plugin_name = plugin_hash['name']
    plugin_path = plugin_hash['path']

    if (plugin_name && plugin_path)
        symlink = File.join(symlink_plugins_dir, plugin_name)
        File.symlink(plugin_path, symlink)

        if plugin_name == 'flutter_ffmpeg'
            pod plugin_name+'/https-gpl', :path => File.join('.symlinks', 'plugins', plugin_name, 'ios')
        else
            pod plugin_name, :path => File.join('.symlinks', 'plugins', plugin_name, 'ios')
        end
    end
  end
end
```

Open Android Studio and edit `build.gradle (app)`:
```
android {
...
    defaultConfig {
        minSdkVersion 24   # ffmpeg requires 24 in minimun
    }
...

    // Some flutter_ffmpeg packages include libc++_shared.so native library.
    // If a second library which also includes libc++_shared.so is added as a dependency, 
    // gradle fails with More than one file was found with OS independent 
    // path 'lib/x86/libc++_shared.so' error message. To fix, add the following
    packagingOptions {
        pickFirst 'lib/x86/libc++_shared.so'
        pickFirst 'lib/x86_64/libc++_shared.so'
        pickFirst 'lib/armeabi-v7a/libc++_shared.so'
        pickFirst 'lib/arm64-v8a/libc++_shared.so'
    }
}
```

주의사항
- 향후 자막 관련 기능 추가 시 setFontDirectory, setFontconfigConfigurationPath 호출 필요 (안하면 Android에서 동작 안하고 에러 출력도 안됨)
