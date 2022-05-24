Type: ConsoleSuggestion


	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleSuggestion
	System.Void .ctor(Engine.Console.ConsoleCommand boundCommand, System.String suggestion)
		this.BoundCommand = boundCommand
		this.Suggestion = suggestion

		System.String string = suggestion.ToLowerInvariant()
		this.SuggestionLowerInvariant = string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleSuggestion
	System.Void .ctor(Engine.Console.ConsoleCommand boundCommand, System.String suggestion, System.String customDescription)
		this.BoundCommand = boundCommand
		this.Suggestion = suggestion

		System.String string = suggestion.ToLowerInvariant()
		this.SuggestionLowerInvariant = string
		this.CustomDescription = customDescription
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleSuggestion
	System.Int32 CompareTo(Engine.Console.ConsoleSuggestion other)
		System.String suggestionLowerInvariant = other.SuggestionLowerInvariant
		System.String suggestionLowerInvariant2 = this.SuggestionLowerInvariant

		System.Int32 int32 = suggestionLowerInvariant2.CompareTo(suggestionLowerInvariant) //(String strB)
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleSuggestion
	System.String Engine.Console.IConsoleSuggestion.get_SuggestionText()
		System.String suggestion = this.Suggestion
		return suggestion



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleSuggestion
	System.String Engine.Console.IConsoleSuggestion.get_SuggestionTextLowerInvariant()
		System.String suggestionLowerInvariant = this.SuggestionLowerInvariant
		return suggestionLowerInvariant



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleSuggestion
	System.String Engine.Console.IConsoleSuggestion.get_SuggestionDescription()
		System.String customDescription = this.CustomDescription
		return customDescription



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleSuggestion
	Engine.Console.ConsoleCommand Engine.Console.IConsoleSuggestion.get_BoundCommand()
		return constant1


