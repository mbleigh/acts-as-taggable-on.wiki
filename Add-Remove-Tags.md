Add tags to the tag_list. Duplicate or blank tags will be ignored.

`tag_list.add("Fun", "Happy")`
Use the :parse option to add an unparsed tag string.

`tag_list.add("Fun, Happy", :parse => true)`

Remove specific tags from the tag_list.

`tag_list.remove("Sad", "Lonely")`
Like #add, the :parse option can be used to remove multiple tags in a string.

`tag_list.remove("Sad, Lonely", :parse => true)`

Source: [RubyDoc](http://rubydoc.info/github/mbleigh/acts-as-taggable-on/TagList:add)