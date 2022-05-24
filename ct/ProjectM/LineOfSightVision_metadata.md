Type: LineOfSightVision:
	Base Class: 
		UnityEngine.Rendering.HighDefinition.CustomPostProcessVolumeComponent

	Interfaces:
		UnityEngine.Rendering.HighDefinition.IPostProcessComponent

	Static Field: kShaderName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Hidden/Shader/LineOfSightVision

	Field: intensity
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FadeDistanceStart
		Type: UnityEngine.Rendering.FloatParameter
		Offset in Defining Type: 0x48
		Has Default: False

	Field: FadeDistanceEnd
		Type: UnityEngine.Rendering.FloatParameter
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x58
		Has Default: False

	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02443BA0
		Ram Offset 0x182444da0
		Virtual Method Slot: 13

	Method: get_injectionPoint:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 8

	Method: Setup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02443E30
		Ram Offset 0x182445030
		Virtual Method Slot: 10

	Method: Render:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02443C40
		Ram Offset 0x182444e40
		Virtual Method Slot: 11

		Parameter 0:
			Name: cmd
			Type: UnityEngine.Rendering.CommandBuffer
			Default Value: 
		Parameter 1:
			Name: camera
			Type: UnityEngine.Rendering.HighDefinition.HDCamera
			Default Value: 
		Parameter 2:
			Name: source
			Type: UnityEngine.Rendering.RTHandle
			Default Value: 
		Parameter 3:
			Name: destination
			Type: UnityEngine.Rendering.RTHandle
			Default Value: 
	Method: Cleanup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02443B40
		Ram Offset 0x182444d40
		Virtual Method Slot: 12

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02443F50
		Ram Offset 0x182445150
		Virtual Method Slot: 65535
