Type: FMOD.Reverb3D:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: handle
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: release:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DCB00
		Ram Offset 0x1815dd700
		Virtual Method Slot: 65535

	Method: set3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DCB80
		Ram Offset 0x1815dd780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 1:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxdistance
			Type: System.Single
			Default Value: 
	Method: get3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DC850
		Ram Offset 0x1815dd450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 1:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxdistance
			Type: System.Single
			Default Value: 
	Method: setProperties:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DCCC0
		Ram Offset 0x1815dd8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: properties
			Type: FMOD.REVERB_PROPERTIES
			Default Value: 
	Method: getProperties:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DC9A0
		Ram Offset 0x1815dd5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: properties
			Type: FMOD.REVERB_PROPERTIES
			Default Value: 
	Method: setActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DCC30
		Ram Offset 0x1815dd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: getActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DC900
		Ram Offset 0x1815dd500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DCD50
		Ram Offset 0x1815dd950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x015DCA30
		Ram Offset 0x1815dd630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Reverb3D_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC530
		Ram Offset 0x1815dd130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Reverb3D_Set3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC5B0
		Ram Offset 0x1815dd1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 2:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxdistance
			Type: System.Single
			Default Value: 
	Method: FMOD5_Reverb3D_Get3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC2C0
		Ram Offset 0x1815dcec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: position
			Type: FMOD.VECTOR
			Default Value: 
		Parameter 2:
			Name: mindistance
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxdistance
			Type: System.Single
			Default Value: 
	Method: FMOD5_Reverb3D_SetProperties:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC6F0
		Ram Offset 0x1815dd2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: properties
			Type: FMOD.REVERB_PROPERTIES
			Default Value: 
	Method: FMOD5_Reverb3D_GetProperties:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC410
		Ram Offset 0x1815dd010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: properties
			Type: FMOD.REVERB_PROPERTIES
			Default Value: 
	Method: FMOD5_Reverb3D_SetActive:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC660
		Ram Offset 0x1815dd260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Reverb3D_GetActive:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC370
		Ram Offset 0x1815dcf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: FMOD5_Reverb3D_SetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC780
		Ram Offset 0x1815dd380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Reverb3D_GetUserData:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x015DC4A0
		Ram Offset 0x1815dd0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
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
		File Offset 0x015DCAC0
		Ram Offset 0x1815dd6c0
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015DC810
		Ram Offset 0x1815dd410
		Virtual Method Slot: 65535
