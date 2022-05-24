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
		File Offset 0x05E8E610
		Ram Offset 0x185e8f810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Guid
			Default Value: 
	Method: getPath:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8E6A0
		Ram Offset 0x185e8f8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8EA00
		Ram Offset 0x185e8fc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: getVolume:
		Accessibility: Public
		Return Type: FMOD.RESULT
		File Offset 0x05E8E960
		Ram Offset 0x185e8fb60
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
		File Offset 0x05E8EBA0
		Ram Offset 0x185e8fda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: System.Single
			Default Value: 
	Method: FMOD_Studio_VCA_IsValid:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05E8E4C0
		Ram Offset 0x185e8f6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vca
			Type: System.IntPtr
			Default Value: 
	Method: FMOD_Studio_VCA_GetID:
		Accessibility: Private
		Return Type: FMOD.RESULT
		File Offset 0x05E8E2E0
		Ram Offset 0x185e8f4e0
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
		File Offset 0x05E8E370
		Ram Offset 0x185e8f570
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
		File Offset 0x05E8E420
		Ram Offset 0x185e8f620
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
		File Offset 0x05E8E540
		Ram Offset 0x185e8f740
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
		File Offset 0x05E8EAA0
		Ram Offset 0x185e8fca0
		Virtual Method Slot: 65535

	Method: clearHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E8E5D0
		Ram Offset 0x185e8f7d0
		Virtual Method Slot: 65535

	Method: isValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E8EAE0
		Ram Offset 0x185e8fce0
		Virtual Method Slot: 65535
