Type: ArgumentSuggestionCollection


	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion> get_Suggestions()
		Engine.Console.SuggestionCollection _Collection = this._Collection

		System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion> suggestions = _Collection.Suggestions
		return suggestions
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	Engine.Console.ConsoleCommand get_BoundCommand()
		Engine.Console.ConsoleCommand BoundCommand = this.<BoundCommand>k__BackingField
		return BoundCommand



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void set_BoundCommand(Engine.Console.ConsoleCommand value)
		this.<BoundCommand>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	static Engine.Console.ArgumentSuggestionCollection Create(Engine.Console.ConsoleCommand boundCommand)
		ulong local1 = 0

		Engine.Console.SuggestionCollection suggestionCollection = Engine.Console.SuggestionCollection.Create()
		Engine.Console.ArgumentSuggestionCollection argumentSuggestionCollection = new Engine.Console.ArgumentSuggestionCollection()

		argumentSuggestionCollection..ctor()
		argumentSuggestionCollection.<BoundCommand>k__BackingField = boundCommand
		argumentSuggestionCollection._Collection = suggestionCollection
		return argumentSuggestionCollection



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	static Engine.Console.ArgumentSuggestionCollection CreateWithFilter(Engine.Console.ConsoleCommand boundCommand, System.String filterString, Engine.Console.SuggestionFilter filterType, Engine.Console.SuggestionSorter sortType)
		System.Int32 local4 = sortType.value__
		System.Int32 local5 = filterType.value__

		Engine.Console.SuggestionCollection suggestionCollection = Engine.Console.SuggestionCollection.CreateWithFilter()
		Engine.Console.ArgumentSuggestionCollection argumentSuggestionCollection = new Engine.Console.ArgumentSuggestionCollection()

		argumentSuggestionCollection..ctor()
		argumentSuggestionCollection.<BoundCommand>k__BackingField = boundCommand
		argumentSuggestionCollection._Collection = suggestionCollection
		return argumentSuggestionCollection



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void .ctor(Engine.Console.ConsoleCommand boundCommand, Engine.Console.SuggestionCollection collection)

		base..ctor()
		this.<BoundCommand>k__BackingField = boundCommand
		this._Collection = collection



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void AddSuggestion(System.String suggestion)
		Engine.Console.ConsoleCommand BoundCommand = this.<BoundCommand>k__BackingField
		Engine.Console.SuggestionCollection _Collection = this._Collection

		System.String string = suggestion.ToLowerInvariant()

		_Collection.AddSuggestion()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void AddSuggestion(System.String suggestion, System.String customDescription)
		Engine.Console.SuggestionCollection _Collection = this._Collection
		Engine.Console.ConsoleCommand BoundCommand = this.<BoundCommand>k__BackingField

		_Collection.AddSuggestion(BoundCommand, suggestion, customDescription) //(ConsoleCommand boundCommand, String suggestion, String customDescription)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void AddSuggestion(Engine.Console.IConsoleSuggestion suggestion)
		Engine.Console.SuggestionCollection _Collection = this._Collection

		_Collection.AddSuggestion(suggestion) //(IConsoleSuggestion suggestion)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void AddSuggestions(System.Collections.Generic.IEnumerable`1<System.String> suggestions)
		Engine.Console.SuggestionCollection _Collection = this._Collection
		Engine.Console.ConsoleCommand BoundCommand = this.<BoundCommand>k__BackingField

		_Collection.AddSuggestions(BoundCommand, suggestions) //(ConsoleCommand boundCommand, IEnumerable`1 suggestions)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void AddSuggestions(System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion> suggestions)
		Engine.Console.SuggestionCollection _Collection = this._Collection

		_Collection.AddSuggestions(suggestions) //(IEnumerable`1 suggestions)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void RemoveSuggestion(System.String suggestion)
		Engine.Console.SuggestionCollection _Collection = this._Collection

		_Collection.RemoveSuggestion(suggestion) //(String suggestion)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ArgumentSuggestionCollection
	System.Void ClearSuggestions()
		Engine.Console.SuggestionCollection _Collection = this._Collection

		_Collection.ClearSuggestions()
		return
		throw new System.NullReferenceException()


