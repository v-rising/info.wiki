Type: MagicaCloth.MagicaMeshCloth:
	Base Class: 
		MagicaCloth.BaseCloth

	Interfaces:

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: ERR_DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: virtualDeformer
		Type: MagicaCloth.MagicaVirtualDeformer
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: virtualDeformerHash
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: virtualDeformerVersion
		Type: System.Int32
		Offset in Defining Type: 0xC4
		Has Default: False

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x01FB4250
		Ram Offset 0x181fb4e50
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FB4260
		Ram Offset 0x181fb4e60
		Virtual Method Slot: 18

	Method: get_Deformer:
		Accessibility: Public
		Return Type: MagicaCloth.VirtualMeshDeformer
		File Offset 0x01FB64B0
		Ram Offset 0x181fb70b0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB5FC0
		Ram Offset 0x181fb6bc0
		Virtual Method Slot: 46

	Method: OnValidate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAF930
		Ram Offset 0x181fb0530
		Virtual Method Slot: 47

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB5C70
		Ram Offset 0x181fb6870
		Virtual Method Slot: 23

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB5C40
		Ram Offset 0x181fb6840
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB5C60
		Ram Offset 0x181fb6860
		Virtual Method Slot: 27

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB5C50
		Ram Offset 0x181fb6850
		Virtual Method Slot: 24

	Method: UserFlag:
		Accessibility: Family
		Return Type: System.UInt32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 52

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 53

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x01FB60F0
		Ram Offset 0x181fb6cf0
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x01FB6120
		Ram Offset 0x181fb6d20
		Virtual Method Slot: 55

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsRequiresDeformer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 56

	Method: GetDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.BaseMeshDeformer
		File Offset 0x01FB42B0
		Ram Offset 0x181fb4eb0
		Virtual Method Slot: 57

	Method: GetMeshData:
		Accessibility: Family
		Return Type: MagicaCloth.MeshData
		File Offset 0x01FB56E0
		Ram Offset 0x181fb62e0
		Virtual Method Slot: 58

	Method: WorkerInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB62D0
		Ram Offset 0x181fb6ed0
		Virtual Method Slot: 59

	Method: SetDeformerUseVertex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB5FE0
		Ram Offset 0x181fb6be0
		Virtual Method Slot: 60

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: deformer
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: ChangeUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FB3F30
		Ram Offset 0x181fb4b30
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CAB30
		Ram Offset 0x1800cb730
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA7A0
		Ram Offset 0x1800cb3a0
		Virtual Method Slot: 36

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAD4B0
		Ram Offset 0x181fae0b0
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01FB6190
		Ram Offset 0x181fb6d90
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FB4380
		Ram Offset 0x181fb4f80
		Virtual Method Slot: 39

	Method: IsValidPointSelect:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FB5B70
		Ram Offset 0x181fb6770
		Virtual Method Slot: 65535

	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FB42F0
		Ram Offset 0x181fb4ef0
		Virtual Method Slot: 41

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
		File Offset 0x01FB4350
		Ram Offset 0x181fb4f50
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FB42C0
		Ram Offset 0x181fb4ec0
		Virtual Method Slot: 43

	Method: GetSelectionList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FB5710
		Ram Offset 0x181fb6310
		Virtual Method Slot: 44

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FB5900
		Ram Offset 0x181fb6500
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x01FB41B0
		Ram Offset 0x181fb4db0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x01FB4010
		Ram Offset 0x181fb4c10
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetParams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FB5C80
		Ram Offset 0x181fb6880
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB64A0
		Ram Offset 0x181fb70a0
		Virtual Method Slot: 65535
