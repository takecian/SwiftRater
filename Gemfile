source 'https://rubygems.org'

ruby file: '.ruby-version'

gem "cocoapods"
# The released CocoaPods Core 1.17.0 caps ActiveSupport below 8.0.
# Use the upstream compatibility fix until it is released (CocoaPods/Core#790).
gem "cocoapods-core", :git => 'https://github.com/CocoaPods/Core', :ref => '192be1ad00bc6b5744183bbea4cd4d71e87a8c5b'
gem "activesupport", '>= 8.0.5.2', '< 8.1' # GHSA-8474-xrp6-wh69
gem "fourflusher", :git => 'https://github.com/CocoaPods/fourflusher', :branch => 'master'
