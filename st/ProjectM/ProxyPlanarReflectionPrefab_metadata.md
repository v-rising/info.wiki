Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Nested Types:
		ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData

	Static Field: DescriptionString
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 
* Influence Volume


	Field: InfluenceVolume
		Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData
		Offset in Defining Type: 0x10
		Has Default: False

	Method: CopyFrom:
		Accessibility: Public
		Return Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab
		File Offset 0x04831230
		Ram Offset 0x184831e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: probe
			Type: UnityEngine.Rendering.HighDefinition.PlanarReflectionProbe
			Default Value: 
	Method: CopyTo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048312F0
		Ram Offset 0x184831ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: probe
			Type: UnityEngine.Rendering.HighDefinition.PlanarReflectionProbe
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab
			Default Value: 
	Method: System.ICloneable.Clone:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
