Type: VersionMismatchError


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VersionMismatchError
	System.String Serialize()
		System.Int32 clientVersion = this.ClientVersion

		System.String string = System.String.Format()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.VersionMismatchError
	static ProjectM.Network.VersionMismatchError Deserialize(System.String data)

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(data) //(String value)

		if (isNullOrEmpty == False)
		    System.Char[] local4 = new System.Char[1]
		    local4[0] = 44

		    System.String[] stringArray = data.Split(local4) //(Char[] separator)

		    if (stringArray.Length == 2)
		        System.String local7 = stringArray[0]

		        System.Boolean boolean = System.Int32.TryParse()
		        System.String local10 = stringArray[1]

		        System.Boolean boolean2 = System.Int32.TryParse()
		        return local2
		    endif
            
		    ulong local13 = 0
		    return local13
		    throw new System.IndexOutOfRangeException()


