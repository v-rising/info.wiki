Type: Helper


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Helper
	static vx_message_base_t NextMessage()
		ulong local0 = 0
		ulong local7 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant23' (constant value of type System.IntPtr)}, local7) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_message_base_t vx_message_base_t = new vx_message_base_t()

		    vx_message_base_t..ctor({'constant23' (constant value of type System.IntPtr)}, True) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local0



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Helper
	static System.Void .cctor()
		ulong local0 = 0
		VivoxUnity.Helper.serialNumber = local0

		..ctor()
		VivoxUnity.Helper.unixEpoch = local0
		return


