Question via email:

> I wanted to ask you if in some way I will be able to modify Cradle in 
> order to create stories at runtime and not only in the unity editor.

The core of Cradle, the Story class, was made with other story formats in mind other than Twine. It is usually used by scripts that are automatically generated from pre-written Twine files, but it can also be used directly in a C# script that generates story content any way it chooses, including dynamically.

The basic idea is that you derive your script from the Story class, populate the Story.Passages dictionary with passages, and give each of those passages some logic that generates StoryOutput objects.

Here's an example:

```c#
using UnityEngine;
using System.Collections.Generic;
using Cradle;
using IStoryThread = System.Collections.Generic.IEnumerable<Cradle.StoryOutput>;

public class ExampleDynamicStory : Story
{
	private void Start()
	{
		base.Init();

		// Load passages from a database and connect them to the dynamic passage content generator
		string[] passageNames = LoadPassageNamesFromDB();
		foreach (string passageName in passageNames)
			Passages[passageName] = new StoryPassage(passageName, new string[] { "some tag" }, DynamicPassageContent);
	}

	// Load metadata from the database and generate text and links that match the current passage
	IStoryThread DynamicPassageContent()
	{
		// First, load the text from this passage from the database and 
		string passageText = LoadTextForPassage(this.CurrentPassageName);
		yield return new StoryText(passageText);

		// Next, get all the links that are defined for this passage and return them
		Dictionary<string, string> linksData = LoadLinksForPassage(this.CurrentPassageName);
		foreach (var entry in linksData)
			yield return new StoryLink(entry.Key, entry.Value);
	}

	// TODO: load passage names from DB
	static string[] LoadPassageNamesFromDB()
	{
		return new string[]
		{
			"Napolean",
			"Louis XIV"
		};
	}

	// TODO: load text from DB for the requested passage 
	static string LoadTextForPassage(string passage)
	{
		return "Once upon a time, etc.";
	}

	// TODO: load links from DB for the requested passage
	static Dictionary<string,string> LoadLinksForPassage(string passage)
	{
		return new Dictionary<string, string>()
		{
			{ "Read more about Napolean", "Napolean" },
			{ "A few more words about Louis", "Louis XIV" }
		};
	}
}
```
