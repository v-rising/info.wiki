Type: ProjectM.Presentation.ProxyLightPrefab:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Static Field: DescriptionString
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 
* Color
* Range
* Intensity
* Light Type (Spot/Point)
* Shape Parameters
* Cookie


	Field: color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x10
		Has Default: False

	Field: range
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: intensity
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: type
		Type: UnityEngine.Rendering.HighDefinition.HDLightType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: cookie
		Type: UnityEngine.Texture
		Offset in Defining Type: 0x30
		Has Default: False

	Field: spotLightShape
		Type: UnityEngine.Rendering.HighDefinition.SpotLightShape
		Offset in Defining Type: 0x38
		Has Default: False

	Field: shapeRadius
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: spotAngle
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: innerSpotPercent
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: aspectRatio
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: shapeWidth
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: shapeHeight
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Method: System.ICloneable.Clone:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 4

	Method: CopyFrom:
		Accessibility: Public
		Return Type: ProjectM.Presentation.ProxyLightPrefab
		File Offset 0x04830E80
		Ram Offset 0x184831a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: light
			Type: UnityEngine.Rendering.HighDefinition.HDAdditionalLightData
			Default Value: 
	Method: CopyTo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04830FA0
		Ram Offset 0x184831ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: light
			Type: UnityEngine.Rendering.HighDefinition.HDAdditionalLightData
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.Presentation.ProxyLightPrefab
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
