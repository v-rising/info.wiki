Type: CachedArrayAllocationException


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CachedArrayAllocationException
	System.Void .ctor(System.IntPtr address, System.Int32 foundLength, System.Int32 expectedLength)

		System.String string = .ToString("X") //(String format)

		System.String string2 = System.String.Format("Cached array allocation has length {0} but expected {1} at {2}", "Cached array allocation has length {0} but expected {1} at {2}", "Cached array allocation has length {0} but expected {1} at {2}", string) //(String format, Object arg0, Object arg1, Object arg2)

		base..ctor(string2) //(String message)
		return


