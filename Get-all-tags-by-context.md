## Background info / Use Case ##
I needed to populate selects with tags by context that would be shared with all models across the application.  I have three contexts: skills, tags, and technologies.  My models resume and portfolio share these contexts but retain the basic ownership and relationships for the associated model which rules out creating separate models for these fields which could be shared without adding complexity (ie. skillable).

Currently ActsAsTaggableOn supports finding by context at the model level but takes a bit of hackery to find by context.  There's no documentation on this that I could find, so I hope this helps someone a few hours of searching and experimenting.  

That being said, I'm sure this can be improved on in terms of efficiency, but for now this does the job and I'm going back to solving more priority issues. 

## Example uses Simple Form and Tag It Rails ##
Install these gems or use your own gem/method

[install Tag-It Rails gem](https://github.com/adorechic/tag-it-rails)

[install Simple Form gem](https://github.com/plataformatec/simple_form)

## Create a method in application helper ##

    def auto_suggestions(context)
      seeds = ActsAsTaggableOn::Tagging.includes(:tag).where(context: context).uniq.pluck(:name)
      return seeds
    end

## Add to JS ##
   
    $("#skills").tagit({
        availableTags: <%=raw auto_suggestions('skills').to_json %>
    });
	
## Add Tag It to input field ##
Remember: all forms for models sharing the contexts should use the same id.

    <%= f.input :skill_list, :input_html=>{:id=>'skills',:value=> @resume.skill_list.to_s} %>