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
		File Offset 0x02FF7A20
		Ram Offset 0x182ff8c20
		Virtual Method Slot: 65535

	Method: set3DAttributes:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF7AA0
		Ram Offset 0x182ff8ca0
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
		File Offset 0x02FF7770
		Ram Offset 0x182ff8970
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
		File Offset 0x02FF7BE0
		Ram Offset 0x182ff8de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: properties
			Type: FMOD.REVERB_PROPERTIES
			Default Value: 
	Method: getProperties:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF78C0
		Ram Offset 0x182ff8ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: properties
			Type: FMOD.REVERB_PROPERTIES
			Default Value: 
	Method: setActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF7B50
		Ram Offset 0x182ff8d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: getActive:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF7820
		Ram Offset 0x182ff8a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: setUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF7C70
		Ram Offset 0x182ff8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: getUserData:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x02FF7950
		Ram Offset 0x182ff8b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userdata
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Reverb3D_Release:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF7450
		Ram Offset 0x182ff8650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reverb3d
			Type: System.IntPtr
			Default Value: 
	Method: FMOD5_Reverb3D_Set3DAttributes:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x02FF74D0
		Ram Offset 0x182ff86d0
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
		File Offset 0x02FF71E0
		Ram Offset 0x182ff83e0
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
		File Offset 0x02FF7610
		Ram Offset 0x182ff8810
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
		File Offset 0x02FF7330
		Ram Offset 0x182ff8530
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
		File Offset 0x02FF7580
		Ram Offset 0x182ff8780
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
		File Offset 0x02FF7290
		Ram Offset 0x182ff8490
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
		File Offset 0x02FF76A0
		Ram Offset 0x182ff88a0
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
		File Offset 0x02FF73C0
		Ram Offset 0x182ff85c0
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
		File Offset 0x02FF79E0
		Ram Offset 0x182ff8be0
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02FF7730
		Ram Offset 0x182ff8930
		Virtual Method Slot: 65535
