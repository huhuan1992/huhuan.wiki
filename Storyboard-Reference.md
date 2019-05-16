StoryBoard是iOS开发中很直观的开发工具，它可以极大的提高开发效率，但是StoryBoard由于能直接描述多个控制器页面，也会引发一些问题。当团队开发时，StoryBoard中的拖入的控制器过多会导致界面错综复杂。并且协同开发中特别容易出现冲突。如果冲突出现了也会特别难以解决，各种连线会直接影响问题排查。  
1.苹果也意识到了这个问题。在iOS 9 以后引入了一个StoryBoard Reference特性。很好的解决了这个问题。  
2.Xcode报storyboardd references cannot be the destinations of relationship segues prior to ios 9.0，是因为这个新特性只支持iOS9及以上版本，需要将Xcode编译最低版本设置为iOS9；