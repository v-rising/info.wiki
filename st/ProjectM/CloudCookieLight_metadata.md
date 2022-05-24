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
		File Offset 0x04A13080
		Ram Offset 0x184a13c80
		Virtual Method Slot: 65535

	Method: HasAllResources:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A11450
		Ram Offset 0x184a12050
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A116E0
		Ram Offset 0x184a122e0
		Virtual Method Slot: 65535

	Method: SetDataAndDispatch:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A13350
		Ram Offset 0x184a13f50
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
		File Offset 0x04A11410
		Ram Offset 0x184a12010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Double
			Default Value: 
	Method: Dispatch:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A106A0
		Ram Offset 0x184a112a0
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
		File Offset 0x04A122B0
		Ram Offset 0x184a12eb0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A12110
		Ram Offset 0x184a12d10
		Virtual Method Slot: 65535

	Method: GetProjectionMatrix:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x04A11030
		Ram Offset 0x184a11c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lookAtPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: GetProjectionMatrixStable:
		Accessibility: Public
		Return Type: Unity.Mathematics.float4x4
		File Offset 0x04A10D50
		Ram Offset 0x184a11950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lookAtPosition
			Type: UnityEngine.Vector3
			Default Value: 
	Method: CalculateCloud:
		Accessibility: Private
		Return Type: ProjectM.CloudInProjectionSpace
		File Offset 0x04A103F0
		Ram Offset 0x184a10ff0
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
		File Offset 0x04A11690
		Ram Offset 0x184a12290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cloud
			Type: ProjectM.CloudInProjectionSpace
			Default Value: 
	Method: OnDrawGizmos:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A122C0
		Ram Offset 0x184a12ec0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A13610
		Ram Offset 0x184a14210
		Virtual Method Slot: 65535
