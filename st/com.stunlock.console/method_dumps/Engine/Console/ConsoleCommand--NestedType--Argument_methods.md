Type: Argument


	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	Engine.Console.ConsoleCommand/ArgumentSuggestionHandling get_SuggestionHandling()
		Engine.Console.ConsoleCommand/ArgumentSuggestionHandling SuggestionHandling = this.<SuggestionHandling>k__BackingField
		return SuggestionHandling



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	System.Void set_SuggestionHandling(Engine.Console.ConsoleCommand/ArgumentSuggestionHandling value)
		this.<SuggestionHandling>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	Engine.Console.ArgumentSuggestionCollection get_DefaultSuggestionCollection()
		Engine.Console.ArgumentSuggestionCollection DefaultSuggestionCollection = this.<DefaultSuggestionCollection>k__BackingField
		return DefaultSuggestionCollection



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	System.Void set_DefaultSuggestionCollection(Engine.Console.ArgumentSuggestionCollection value)
		this.<DefaultSuggestionCollection>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	System.Void .ctor(Engine.Console.ConsoleCommand parentCommand, System.Int32 argumentID, System.String argumentName, System.String argumentDescription)

		base..ctor()
		this.ParentCommand = parentCommand
		this.ArgumentName = argumentName
		this.ArgumentID = argumentID
		this.ArgumentDescription = 0
		ulong local6 = 0
		this.SuggestionSorting = local6

		Engine.Console.ArgumentSuggestionCollection argumentSuggestionCollection = Engine.Console.ArgumentSuggestionCollection.Create(parentCommand) //(ConsoleCommand boundCommand)
		this.<DefaultSuggestionCollection>k__BackingField = argumentSuggestionCollection
		this.<SuggestionHandling>k__BackingField = local6
		this._HasBeenInitializedDelayed = local6
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	System.Void ClearSuggestionHandlers()
		this._GetDynamicArguments = 0



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	System.Void SetSuggestionHandling_DelayedInitialization(System.Action`1<Engine.Console.ArgumentSuggestionCollection> getMethod)
		this._GetDynamicArguments = 0
		this._GetDelayedArguments = 0
		this._GetDelayedArguments = getMethod
		this.<SuggestionHandling>k__BackingField = 1
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	System.Void SetSuggestionHandling_Dynamic(System.Action`1<Engine.Console.ArgumentSuggestionCollection> getMethod)
		this._GetDynamicArguments = 0
		this._GetDynamicArguments = getMethod
		this.<SuggestionHandling>k__BackingField = 2
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	System.Void SetSuggestionHandling_DynamicFullyCustom(Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate getMethod)
		this._GetDynamicArguments = 0
		this._GetDynamicFullyCustom = 0
		this._GetDynamicFullyCustom = getMethod
		this.<SuggestionHandling>k__BackingField = 3
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleCommand/Argument
	Engine.Console.ISuggestionCollection GetArgumentSuggestions(Engine.Console.ConsoleCommand/UserTextInput input, System.String& customArgumentDescription, System.Int32& internalArgumentWriteOffset)
		ulong local4 = 0
		customArgumentDescription. = local4
		internalArgumentWriteOffset.m_value = local4
		Engine.Console.ConsoleCommand/ArgumentSuggestionHandling SuggestionHandling = this.<SuggestionHandling>k__BackingField

		if (SuggestionHandling != 0)

		    if (SuggestionHandling != 1)

		        if (SuggestionHandling != 3)

		            if (SuggestionHandling == 2)

		                if (this._GetDynamicArguments != local4)
		                    Engine.Console.SuggestionSorter suggestionSorting = this.SuggestionSorting
		                    Engine.Console.SuggestionFilter suggestionFiltering = this.SuggestionFiltering
		                    System.String currentArgumentInput = input.CurrentArgumentInput
		                    Engine.Console.ConsoleCommand parentCommand = this.ParentCommand

		                    Engine.Console.ArgumentSuggestionCollection argumentSuggestionCollection = Engine.Console.ArgumentSuggestionCollection.CreateWithFilter(parentCommand, currentArgumentInput, suggestionFiltering, suggestionSorting) //(ConsoleCommand boundCommand, String filterString, SuggestionFilter filterType, SuggestionSorter sortType)
		                    System.Action`1<Engine.Console.ArgumentSuggestionCollection> _GetDynamicArguments = this._GetDynamicArguments

		                    _GetDynamicArguments.Invoke(argumentSuggestionCollection) //(T obj)
		                    return argumentSuggestionCollection
		                endif
                        
		                Engine.Console.ConsoleCommand/GetArgumentSuggestionsDelegate _GetDynamicFullyCustom = this._GetDynamicFullyCustom

		                if (_GetDynamicFullyCustom != 0)
		                    System.String currentArgumentInput2 = input.CurrentArgumentInput

		                    Engine.Console.ISuggestionCollection iSuggestionCollection = _GetDynamicFullyCustom.Invoke()
		                endif
                        

		                if (this._HasBeenInitializedDelayed == local4)

		                    if (this._GetDelayedArguments != local4)
		                        Engine.Console.ArgumentSuggestionCollection DefaultSuggestionCollection = this.<DefaultSuggestionCollection>k__BackingField

		                        DefaultSuggestionCollection.ClearSuggestions()
		                        System.Action`1<Engine.Console.ArgumentSuggestionCollection> _GetDelayedArguments = this._GetDelayedArguments
		                        Engine.Console.ArgumentSuggestionCollection DefaultSuggestionCollection2 = this.<DefaultSuggestionCollection>k__BackingField

		                        _GetDelayedArguments.Invoke(DefaultSuggestionCollection2) //(T obj)
		                        this._HasBeenInitializedDelayed = True
		                    endif
                            
		                    Engine.Console.SuggestionSorter suggestionSorting2 = this.SuggestionSorting
		                    Engine.Console.SuggestionFilter suggestionFiltering2 = this.SuggestionFiltering
		                    System.String currentArgumentInput3 = input.CurrentArgumentInput

		                    Engine.Console.SuggestionCollection suggestionCollection = Engine.Console.SuggestionCollection.CreateWithFilter(currentArgumentInput3, suggestionFiltering2, suggestionSorting2) //(String filterString, SuggestionFilter filterType, SuggestionSorter sortType)
		                    Engine.Console.ArgumentSuggestionCollection DefaultSuggestionCollection3 = this.<DefaultSuggestionCollection>k__BackingField

		                    System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion> suggestions = DefaultSuggestionCollection3.Suggestions

		                    suggestionCollection.AddSuggestions(suggestions) //(IEnumerable`1 suggestions)
		                endif
                        
		                throw new System.NullReferenceException()
		            endif
                    

		            Engine.Console.ConsoleCommand/ArgumentSuggestionHandling suggestionHandling = this.SuggestionHandling
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            System.String string = System.String.Concat()
		            System.Exception exception = new System.Exception()

		            exception..ctor(string) //(String message)


