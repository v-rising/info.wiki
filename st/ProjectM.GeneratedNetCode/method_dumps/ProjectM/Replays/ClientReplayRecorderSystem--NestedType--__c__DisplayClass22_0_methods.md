Type: <>c__DisplayClass22_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass22_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass22_0
	System.Boolean <RemoveOldReplays>b__0(System.IO.FileInfo a)
		System.Text.RegularExpressions.Regex regex = this.regex

		System.String name = a.Name

		System.Text.RegularExpressions.Match match = regex.Match(name) //(String input)

		System.Boolean success = match.Success
		return success
		throw new System.NullReferenceException()


