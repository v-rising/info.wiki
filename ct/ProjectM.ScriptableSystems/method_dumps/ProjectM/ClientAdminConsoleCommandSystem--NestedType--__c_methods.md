Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/<>c
	static System.Void .cctor()
		ProjectM.ClientAdminConsoleCommandSystem/<>c enumeratorInstance = new ProjectM.ClientAdminConsoleCommandSystem/<>c()

		enumeratorInstance..ctor()
		ProjectM.ClientAdminConsoleCommandSystem/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/<>c
	System.Void <OnCreateConsoleCommands>b__2_1(Engine.Console.ArgumentSuggestionCollection suggestions)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'AdminLevel' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.String[] names = System.Enum.GetNames(typeFromHandle) //(Type enumType)
		ulong local6 = 0
		System.Int32 length = names.Length

		if (local6 < length)
		    System.String string = names[local6]

		    System.String string2 = string.ToString()

		    suggestions.AddSuggestion(string2) //(String suggestion)
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/<>c
	System.Boolean <OnCreateConsoleCommands>b__2_7(ProjectM.Network.User user)
		  = user.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/<>c
	System.Void <OnCreateConsoleCommands>b__2_5(Engine.Console.ArgumentSuggestionCollection suggestions)

		suggestions.AddSuggestion("All") //(String suggestion)

		suggestions.AddSuggestion("Current") //(String suggestion)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/<>c
	System.Int32 <PerformanceTestChunks>b__18_0(UnityEngine.Vector2Int a)
		System.Int32 local2 = a.m_X
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientAdminConsoleCommandSystem/<>c
	System.Int32 <PerformanceTestChunks>b__18_1(UnityEngine.Vector2Int a)
		System.Int32 local2 = a.m_X
		return local2


