Type: MagicaCloth.RenderMeshDeformer:
	Base Class: 
		MagicaCloth.BaseMeshDeformer

	Interfaces:
		MagicaCloth.IBoneReplace

	Nested Types:
		MagicaCloth.RenderMeshDeformer/RecalculateMode

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: normalAndTangentUpdateMode
		Type: MagicaCloth.RenderMeshDeformer/RecalculateMode
		Offset in Defining Type: 0x48
		Has Default: False

	Field: sharedMesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x50
		Has Default: False

	Field: meshOptimize
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: renderer
		Type: UnityEngine.Renderer
		Offset in Defining Type: 0x60
		Has Default: False

	Field: meshFilter
		Type: UnityEngine.MeshFilter
		Offset in Defining Type: 0x68
		Has Default: False

	Field: skinMeshRenderer
		Type: UnityEngine.SkinnedMeshRenderer
		Offset in Defining Type: 0x70
		Has Default: False

	Field: originalBones
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: boneList
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: mesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <IsChangePosition>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <IsChangeNormalTangent>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x91
		Has Default: False

	Field: <IsChangeBoneWeights>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x92
		Has Default: False

	Field: oldUse
		Type: System.Boolean
		Offset in Defining Type: 0x93
		Has Default: False

	Field: <IsWriteSkip>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x94
		Has Default: False

	Method: get_IsChangePosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D11EA0
		Ram Offset 0x180d130a0
		Virtual Method Slot: 65535

	Method: set_IsChangePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D11EC0
		Ram Offset 0x180d130c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsChangeNormalTangent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01221D70
		Ram Offset 0x181222f70
		Virtual Method Slot: 65535

	Method: set_IsChangeNormalTangent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03612BD0
		Ram Offset 0x183613dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsChangeBoneWeights:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01221D60
		Ram Offset 0x181222f60
		Virtual Method Slot: 65535

	Method: set_IsChangeBoneWeights:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03612BC0
		Ram Offset 0x183613dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsWriteSkip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01221D80
		Ram Offset 0x181222f80
		Virtual Method Slot: 65535

	Method: set_IsWriteSkip:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03612BE0
		Ram Offset 0x183613de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03610600
		Ram Offset 0x183611800
		Virtual Method Slot: 31

	Method: get_SharedMesh:
		Accessibility: Public
		Return Type: UnityEngine.Mesh
		File Offset 0x00C74560
		Ram Offset 0x180c75760
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036122D0
		Ram Offset 0x1836134d0
		Virtual Method Slot: 65535

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03611AA0
		Ram Offset 0x183612ca0
		Virtual Method Slot: 15

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036118E0
		Ram Offset 0x183612ae0
		Virtual Method Slot: 21

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036119C0
		Ram Offset 0x183612bc0
		Virtual Method Slot: 22

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036100A0
		Ram Offset 0x1836112a0
		Virtual Method Slot: 16

	Method: SetRecalculateNormalAndTangentMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03612880
		Ram Offset 0x183613a80
		Virtual Method Slot: 65535

	Method: ChangeUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03610010
		Ram Offset 0x183611210
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ChangeCalculation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360FF70
		Ram Offset 0x183611170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: IsMeshUse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03611860
		Ram Offset 0x183612a60
		Virtual Method Slot: 23

	Method: IsActiveMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036117E0
		Ram Offset 0x1836129e0
		Virtual Method Slot: 24

	Method: AddUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360FBF0
		Ram Offset 0x183610df0
		Virtual Method Slot: 25

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: RemoveUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03612320
		Ram Offset 0x183613520
		Virtual Method Slot: 26

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: get_IsRendererVisible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03612B30
		Ram Offset 0x183613d30
		Virtual Method Slot: 65535

	Method: Finish:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03610130
		Ram Offset 0x183611330
		Virtual Method Slot: 20

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036126A0
		Ram Offset 0x1836138a0
		Virtual Method Slot: 39

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036106A0
		Ram Offset 0x1836118a0
		Virtual Method Slot: 36

		Parameter 0:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 1:
			Name: wnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 2:
			Name: wtanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
	Method: GetEditorTriangleList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03610A20
		Ram Offset 0x183611c20
		Virtual Method Slot: 37

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 38

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 32

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03612960
		Ram Offset 0x183613b60
		Virtual Method Slot: 33

	Method: GetTargetSharedMesh:
		Accessibility: Private
		Return Type: UnityEngine.Mesh
		File Offset 0x03611620
		Ram Offset 0x183612820
		Virtual Method Slot: 65535

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03610AF0
		Ram Offset 0x183611cf0
		Virtual Method Slot: 35

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03612B20
		Ram Offset 0x183613d20
		Virtual Method Slot: 65535
