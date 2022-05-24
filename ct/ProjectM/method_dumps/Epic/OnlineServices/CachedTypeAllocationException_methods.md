Type: CachedTypeAllocationException


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CachedTypeAllocationException
	System.Void .ctor(System.IntPtr address, System.Type foundType, System.Type expectedType)

		System.String string = .ToString("X") //(String format)

		System.String string2 = System.String.Format("Cached allocation is '{0}' but expected '{1}' at {2}", foundType, expectedType, string) //(String format, Object arg0, Object arg1, Object arg2)

		base..ctor(string2) //(String message)
		return


