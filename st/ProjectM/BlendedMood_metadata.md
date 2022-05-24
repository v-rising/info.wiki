Type: ProjectM.Presentation.BlendedMood:
	Base Class: 
		System.Object

	Interfaces:

	Field: Components
		Type: System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B3FB0
		Ram Offset 0x1847b4bb0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B3CC0
		Ram Offset 0x1847b48c0
		Virtual Method Slot: 65535

	Method: SetDefaultProfile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B3DF0
		Ram Offset 0x1847b49f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stack
			Type: UnityEngine.Rendering.VolumeStack
			Default Value: 
		Parameter 1:
			Name: profile
			Type: UnityEngine.Rendering.VolumeProfile
			Default Value: 
	Method: CopyValuesFromComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047B3B10
		Ram Offset 0x1847b4710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceComponent
			Type: UnityEngine.Rendering.VolumeComponent
			Default Value: 
		Parameter 1:
			Name: destinationComponent
			Type: UnityEngine.Rendering.VolumeComponent
			Default Value: 
	Method: BlendProfiles:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047B37D0
		Ram Offset 0x1847b43d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stack
			Type: UnityEngine.Rendering.VolumeStack
			Default Value: 
		Parameter 1:
			Name: components
			Type: System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent>
			Default Value: 
		Parameter 2:
			Name: interpFactor
			Type: System.Single
			Default Value: 