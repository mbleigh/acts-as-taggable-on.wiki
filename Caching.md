Referencing the [stack overflow question](http://stackoverflow.com/a/5773013/980085) on how to cache the tags.

the example model
``` ruby
class Product < ActiveRecord::Base
  acts_as_taggable_on :categories
end
```

the caching migration:
``` ruby
class AddCachedCategoryListToProducts < ActiveRecord::Migration
  def self.up
    add_column :products,  :cached_category_list, :string
    Product.reset_column_information
    # next line makes ActsAsTaggableOn see the new column and create cache methods
    ActsAsTaggableOn::Taggable::Cache.included(Product)
    Product.find_each(:batch_size => 1000) do |p|
      p.category_list # it seems you need to do this first to generate the list
      p.save!
    end    
  end
end
```