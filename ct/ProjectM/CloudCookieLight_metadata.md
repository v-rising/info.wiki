Type: ProjectM.CloudCookieLight:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Static Field: MAX_CLOUDS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 300

	Field: CookieResolution
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CookieSize
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Shader
		Type: UnityEngine.ComputeShader
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DrawGizmos
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DrawGameplayPointGizmos
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: _RenderTexture
		Type: UnityEngine.RenderTexture
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CloudsComputeBuffer
		Type: UnityEngine.ComputeBuffer
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Camera
		Type: UnityEngine.Camera
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CloudManager
		Type: CloudManager
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Clouds
		Type: ProjectM.CloudInProjectionSpace[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DotsSystemControlUpdate
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02474DA0
		Ram Offset 0x182475fa0
		Virtual Method Slot: 65535

	Method: HasAllResources:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02473170
		Ram Offset 0x182474370
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02473400
		Ram Offset 0x182474600
		Virtual Method Slot: 65535

	Method: SetDataAndDispatch:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02475070
		Ram Offset 0x182476270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clouds
			Type: Unity.Collections.NativeList`1<ProjectM.CloudInProjectionSpace>
			Default Value: 
		Parameter 1:
			Name: cloudShadowCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: cloudLightCount
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: dynamicCloudsEnabled
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: lightForward
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 5:
			Name: time
			Type: System.Double
			Default Value: 
		Parameter 6:
			Name: cloudiness
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: projectionMatrix
			Type: Unity.Mathematics.float4x4
			Default Value: 
	Method: GetWindVector:
		Accessibility: Public
		Return Type: Unity.Mathematics.double2
		File Offset 0x02473130
		Ram Offset 0x182474330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Double
			Default Value: 
	Method: Dispatch:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x024723C0
		Ram Offset 0x1824735c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cloudShadowCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cloudLightCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dynamicCloudsEnabled
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: lightForward
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 4:
			Name: time
			Type: System.Double
			Default Value: 
		Parameter 5:
			Name: cloudiness
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: projectionMatrix
			Type: UnityEngine.Matrix4x4
			Default Value: 
	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02473FD0
		Ram Offset 0x1824751d0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02473E30
		Ram Offset 0x182475030
		Virtual Method Slot: 65535

	Method: GetProjectionMatrix:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x02472D50
		Ram Offset 0x182473f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lookAtPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: GetProjectionMatrixStable:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x02472A70
		Ram Offset 0x182473c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lookAtPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: CalculateCloud:
		Accessibility: Private
		Return Type: ProjectM.CloudInProjectionSpace
		File Offset 0x02472110
		Ram Offset 0x182473310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: projectionMatrix
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 1:
			Name: ligthRight
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: cloud
			Type: ProjectM.CloudCookieAuthoring
			Default Value: 
	Method: IsCloudInFrustrum:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x024733B0
		Ram Offset 0x1824745b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cloud
			Type: ProjectM.CloudInProjectionSpace
			Default Value: 
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02473FE0
		Ram Offset 0x1824751e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02475330
		Ram Offset 0x182476530
		Virtual Method Slot: 65535
