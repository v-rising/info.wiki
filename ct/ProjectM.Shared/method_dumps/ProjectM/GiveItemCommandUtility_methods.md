Type: GiveItemCommandUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.GiveItemCommandUtility
	static System.String GenerateGiveItemParameterString(ProjectM.PrefabGUID prefabGuid, System.Boolean surroundWithCitationMarks)
		System.Int32 local2 = prefabGuid.GuidHash

		if (surroundWithCitationMarks != False)
		endif
        

		System.String string = System.String.Format("{0}{1}", " - Guid: ", ""{0}{1}"") //(String format, Object arg0, Object arg1)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.GiveItemCommandUtility
	static System.Void RunGiveItemCommand(ProjectM.PrefabGUID prefabGuid, System.Int32 amount, System.Boolean showInConsole, System.String optionalName)
		System.Int32 local4 = prefabGuid.GuidHash
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		System.String string = System.String.Format("{0}{1}", " - Guid: ", ""{0}{1}"") //(String format, Object arg0, Object arg1)

		System.String string2 = System.String.Format("give "{0} {1}" {2}", optionalName, string, string) //(String format, Object arg0, Object arg1, Object arg2)

		Commands.TryCommand(string2, showInConsole) //(String text, Boolean showInConsole)
		return
		throw new System.NullReferenceException()


