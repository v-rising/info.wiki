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
		File Offset 0x015B3980
		Ram Offset 0x1815b4580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: getPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B3AA0
		Ram Offset 0x1815b46a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: unload:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B46F0
		Ram Offset 0x1815b52f0
		Virtual Method Slot: 65535

	Method: loadSampleData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B4560
		Ram Offset 0x1815b5160
		Virtual Method Slot: 65535

	Method: unloadSampleData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B4670
		Ram Offset 0x1815b5270
		Virtual Method Slot: 65535

	Method: getLoadingState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B3A10
		Ram Offset 0x1815b4610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: getSampleLoadingState:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B3D60
		Ram Offset 0x1815b4960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: FMOD.Studio.LOADING_STATE
			Default Value: 
	Method: getStringCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B3DF0
		Ram Offset 0x1815b49f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getStringInfo:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B3E80
		Ram Offset 0x1815b4a80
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
		File Offset 0x015B3760
		Ram Offset 0x1815b4360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getEventList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B3770
		Ram Offset 0x1815b4370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.EventDescription[]
			Default Value: 
	Method: getBusCount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B3540
		Ram Offset 0x1815b4140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getBusList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B3550
		Ram Offset 0x1815b4150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.Bus[]
			Default Value: 
	Method: getVCACount:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B4240
		Ram Offset 0x1815b4e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: getVCAList:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B4250
		Ram Offset 0x1815b4e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: FMOD.Studio.VCA[]
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B41B0
		Ram Offset 0x1815b4db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015B45E0
		Ram Offset 0x1815b51e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x015B3270
		Ram Offset 0x1815b3e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_GetID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B2CE0
		Ram Offset 0x1815b38e0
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
		File Offset 0x015B2E00
		Ram Offset 0x1815b3a00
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
		File Offset 0x015B3480
		Ram Offset 0x1815b4080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_LoadSampleData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B32F0
		Ram Offset 0x1815b3ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_UnloadSampleData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B3400
		Ram Offset 0x1815b4000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bank
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_Bank_GetLoadingState:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015B2D70
		Ram Offset 0x1815b3970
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
		File Offset 0x015B2EB0
		Ram Offset 0x1815b3ab0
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
		File Offset 0x015B2F40
		Ram Offset 0x1815b3b40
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
		File Offset 0x015B2FD0
		Ram Offset 0x1815b3bd0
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
		File Offset 0x015B2B90
		Ram Offset 0x1815b3790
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
		File Offset 0x015B2C20
		Ram Offset 0x1815b3820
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
		File Offset 0x015B2A40
		Ram Offset 0x1815b3640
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
		File Offset 0x015B2AD0
		Ram Offset 0x1815b36d0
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
		File Offset 0x015B3120
		Ram Offset 0x1815b3d20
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
		File Offset 0x015B31B0
		Ram Offset 0x1815b3db0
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
		File Offset 0x015B3090
		Ram Offset 0x1815b3c90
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
		File Offset 0x015B3370
		Ram Offset 0x1815b3f70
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
		File Offset 0x005C9050
		Ram Offset 0x1805c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ptr
			Type: System.IntPtr
			Default Value: 
	Method: hasHandle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015B4460
		Ram Offset 0x1815b5060
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015B3500
		Ram Offset 0x1815b4100
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015B44A0
		Ram Offset 0x1815b50a0
		Virtual Method Slot: 65535
