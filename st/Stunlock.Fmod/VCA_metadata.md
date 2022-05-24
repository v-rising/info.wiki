Type: FMOD.Studio.VCA:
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
		File Offset 0x045691D0
		Ram Offset 0x184569dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: getPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04569260
		Ram Offset 0x184569e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x045695C0
		Ram Offset 0x18456a1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04569520
		Ram Offset 0x18456a120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: finalvolume
			Type: System.Single
			Default Value: 
	Method: setVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x04569760
		Ram Offset 0x18456a360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_VCA_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04569080
		Ram Offset 0x184569c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vca
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_VCA_GetID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04568EA0
		Ram Offset 0x184569aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vca
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: FMOD_Studio_VCA_GetPath:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04568F30
		Ram Offset 0x184569b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vca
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
	Method: FMOD_Studio_VCA_GetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04568FE0
		Ram Offset 0x184569be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vca
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: finalvolume
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_VCA_SetVolume:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x04569100
		Ram Offset 0x184569d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vca
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: volume
			Type: System.Single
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
		File Offset 0x04569660
		Ram Offset 0x18456a260
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04569190
		Ram Offset 0x184569d90
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x045696A0
		Ram Offset 0x18456a2a0
		Virtual Method Slot: 65535
