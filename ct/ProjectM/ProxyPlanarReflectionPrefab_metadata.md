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
		File Offset 0x02053B30
		Ram Offset 0x182054d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: probe
			Type: UnityEngine.Rendering.HighDefinition.PlanarReflectionProbe
			Default Value: 
	Method: CopyTo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02053BF0
		Ram Offset 0x182054df0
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
		File Offset 0x00C83980
		Ram Offset 0x180c84b80
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
