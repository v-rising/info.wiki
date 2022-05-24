Type: <>c__DisplayClass4_0


	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c__DisplayClass4_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/<>c__DisplayClass4_0
	Engine.Console.ISuggestionCollection <OnCreateConsoleCommands>b__2(Engine.Console.ConsoleCommand/UserTextInput input, System.String& description, System.Int32& offset)
		ulong local4 = 0
		description. = "Which system?"
		offset.m_value = local4
		ulong local5 = 0

		System.Boolean boolean = .TryGetValue(local5, local4) //(TKey key, TValue& value)

		if (boolean != False)
		    System.String currentArgumentInput = input.CurrentArgumentInput
		    System.Int32 1 = 1
		    Engine.Console.DefaultConsoleCommand setSystemEnabledCommand = this.setSystemEnabledCommand
		    ulong local9 = 0

		    Engine.Console.ArgumentSuggestionCollection argumentSuggestionCollection = Engine.Console.ArgumentSuggestionCollection.CreateWithFilter(setSystemEnabledCommand, currentArgumentInput, 1, local9) //(ConsoleCommand boundCommand, String filterString, SuggestionFilter filterType, SuggestionSorter sortType)

		    System.Boolean boolean2 = System.String.Equals(local4, "client") //(String a, String b)
		    ProjectM.DefaultWorldConsoleCommandSystem <>4__this = this.<>4__this

		    if (boolean2 == False)

		        Unity.Entities.World world = <>4__this.World

		        ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		        if (existingSystem == 0)
                    goto INSN_18117F5C4
                endif

		        Unity.Entities.World serverWorld = existingSystem.ServerWorld
		    else

		        Unity.Entities.World world2 = <>4__this.World

		        ProjectM.ClientWorldManager existingSystem2 = world2.GetExistingSystem<ProjectM.ClientWorldManager>()

		        if (existingSystem2 != 0)

		            Unity.Entities.World activeClientWorld = existingSystem2.ActiveClientWorld
		        else
		        endif
                
		          = local4.

		        System.Int32 count = .Count

		        if (local4 >= count)
                    goto INSN_18117F65C
                endif
		          = local4.

		        Unity.Entities.ComponentSystemBase item = .Item

		        System.Type type = item.GetType()

		        System.String name = type.Name

		        argumentSuggestionCollection.AddSuggestion(name) //(String suggestion)
		        local4 += 1

		        INSN_18117F65C:
		        return argumentSuggestionCollection
		    endif
            
		    throw new System.NullReferenceException()


