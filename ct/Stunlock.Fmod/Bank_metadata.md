Type: FMOD.Studio.Bank:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: getID:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCECA0
		Ram Offset 0x182fcfea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: getPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCEDC0
		Ram Offset 0x182fcffc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: unload:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCFA10
		Ram Offset 0x182fd0c10
		Virtual Method Slot: 65535

	Method: loadSampleData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF880
		Ram Offset 0x182fd0a80
		Virtual Method Slot: 65535

	Method: unloadSampleData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF990
		Ram Offset 0x182fd0b90
		Virtual Method Slot: 65535

	Method: getLoadingState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCED30
		Ram Offset 0x182fcff30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: getSampleLoadingState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF080
		Ram Offset 0x182fd0280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: getStringCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF110
		Ram Offset 0x182fd0310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getStringInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF1A0
		Ram Offset 0x182fd03a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 2:
			Name: path
			Type: System.String
			Default Value: 
	Method: getEventCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCEA80
		Ram Offset 0x182fcfc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getEventList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCEA90
		Ram Offset 0x182fcfc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.EventDescription[]
			Default Value: 
	Method: getBusCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCE860
		Ram Offset 0x182fcfa60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getBusList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCE870
		Ram Offset 0x182fcfa70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.Bus[]
			Default Value: 
	Method: getVCACount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF560
		Ram Offset 0x182fd0760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getVCAList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF570
		Ram Offset 0x182fd0770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.VCA[]
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF4D0
		Ram Offset 0x182fd06d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FCF900
		Ram Offset 0x182fd0b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02FCE590
		Ram Offset 0x182fcf790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_GetID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE000
		Ram Offset 0x182fcf200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: FMOD_Studio_Bank_GetPath:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE120
		Ram Offset 0x182fcf320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: path
			Type: System.IntPtr
			Default Value: 
		Parameter 2:
			Name: size
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: retrieved
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_Unload:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE7A0
		Ram Offset 0x182fcf9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_LoadSampleData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE610
		Ram Offset 0x182fcf810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_UnloadSampleData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE720
		Ram Offset 0x182fcf920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_GetLoadingState:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE090
		Ram Offset 0x182fcf290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: FMOD_Studio_Bank_GetSampleLoadingState:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE1D0
		Ram Offset 0x182fcf3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: FMOD_Studio_Bank_GetStringCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE260
		Ram Offset 0x182fcf460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_GetStringInfo:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE2F0
		Ram Offset 0x182fcf4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: id
			Type: System.Guid
			Default Value: 
		Parameter 3:
			Name: path
			Type: System.IntPtr
			Default Value: 
		Parameter 4:
			Name: size
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: retrieved
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_GetEventCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCDEB0
		Ram Offset 0x182fcf0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_GetEventList:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCDF40
		Ram Offset 0x182fcf140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: array
			Type: System.IntPtr[]
			Default Value: 
		Parameter 2:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_GetBusCount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCDD60
		Ram Offset 0x182fcef60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_GetBusList:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCDDF0
		Ram Offset 0x182fceff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: array
			Type: System.IntPtr[]
			Default Value: 
		Parameter 2:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_GetVCACount:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE440
		Ram Offset 0x182fcf640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_GetVCAList:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE4D0
		Ram Offset 0x182fcf6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: array
			Type: System.IntPtr[]
			Default Value: 
		Parameter 2:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: FMOD_Studio_Bank_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE3B0
		Ram Offset 0x182fcf5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FCE690
		Ram Offset 0x182fcf890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4850
		Ram Offset 0x180cc5a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
	Method: hasHandle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FCF780
		Ram Offset 0x182fd0980
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FCE820
		Ram Offset 0x182fcfa20
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02FCF7C0
		Ram Offset 0x182fd09c0
		Virtual Method Slot: 65535
