Type: ProjectM.Presentation.SetVisionDataSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.SetVisionDataSystem/LastFrameState

	Field: _Settings
		Type: ProjectM.LineOfSightVisionSettings
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CalculateVisionSystem
		Type: ProjectM.Presentation.CalculateVisionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ComputeShader
		Type: UnityEngine.ComputeShader
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SmallRenderTexture
		Type: UnityEngine.RenderTexture
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UpscaledRenderTexture
		Type: UnityEngine.RenderTexture
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _LastFrameRenderTexture
		Type: UnityEngine.RenderTexture
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _RawDataTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _DefaultTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _LastFrameState
		Type: ProjectM.Presentation.SetVisionDataSystem/LastFrameState
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EF3F0
		Ram Offset 0x1821f05f0
		Virtual Method Slot: 5

	Method: MakeSureLastFrameTextureIsSameSizeAsCurrent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021EF1C0
		Ram Offset 0x1821f03c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentTexture
			Type: UnityEngine.Texture
			Default Value: 
	Method: CreateRawDataTexture:
		Accessibility: Private
		Return Type: UnityEngine.Texture2D
		File Offset 0x021EF100
		Ram Offset 0x1821f0300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pointSampling
			Type: System.Boolean
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EF710
		Ram Offset 0x1821f0910
		Virtual Method Slot: 9

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EF7F0
		Ram Offset 0x1821f09f0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EF860
		Ram Offset 0x1821f0a60
		Virtual Method Slot: 13

	Method: SetDefaultShaderData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F0090
		Ram Offset 0x1821f1290
		Virtual Method Slot: 65535

	Method: SetShaderData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F00F0
		Ram Offset 0x1821f12f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: texture
			Type: UnityEngine.Texture
			Default Value: 
		Parameter 1:
			Name: offset
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: scale
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 3:
			Name: playerPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: enabled
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
