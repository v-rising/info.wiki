Type: MagicaCloth.MagicaMeshSpring:
	Base Class: 
		MagicaCloth.BaseCloth

	Interfaces:

	Nested Types:
		MagicaCloth.MagicaMeshSpring/Axis

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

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

	Field: centerTransform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: directionAxis
		Type: MagicaCloth.MagicaMeshSpring/Axis
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: springData
		Type: MagicaCloth.SpringData
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: springDataHash
		Type: System.Int32
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: springDataVersion
		Type: System.Int32
		Offset in Defining Type: 0xE4
		Has Default: False

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x021EE630
		Ram Offset 0x1821ef230
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x021EE640
		Ram Offset 0x1821ef240
		Virtual Method Slot: 18

	Method: get_Deformer:
		Accessibility: Public
		Return Type: MagicaCloth.VirtualMeshDeformer
		File Offset 0x021EFF40
		Ram Offset 0x1821f0b40
		Virtual Method Slot: 65535

	Method: get_SpringData:
		Accessibility: Public
		Return Type: MagicaCloth.SpringData
		File Offset 0x018BD390
		Ram Offset 0x1818bdf90
		Virtual Method Slot: 65535

	Method: get_UseVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x021F0000
		Ram Offset 0x1821f0c00
		Virtual Method Slot: 65535

	Method: get_CenterTransform:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x01531650
		Ram Offset 0x181532250
		Virtual Method Slot: 65535

	Method: set_CenterTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019F3FC0
		Ram Offset 0x1819f4bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_DirectionAxis:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaMeshSpring/Axis
		File Offset 0x021EFFF0
		Ram Offset 0x1821f0bf0
		Virtual Method Slot: 65535

	Method: set_DirectionAxis:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F0090
		Ram Offset 0x1821f0c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MagicaMeshSpring/Axis
			Default Value: 
	Method: get_CenterTransformDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x021EFD60
		Ram Offset 0x1821f0960
		Virtual Method Slot: 65535

	Method: GetDeformerData:
		Accessibility: Public
		Return Type: MagicaCloth.SpringData/DeformerData
		File Offset 0x021EE6D0
		Ram Offset 0x1821ef2d0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EF6C0
		Ram Offset 0x1821f02c0
		Virtual Method Slot: 46

	Method: OnValidate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAF930
		Ram Offset 0x181fb0530
		Virtual Method Slot: 47

	Method: ClothInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EE270
		Ram Offset 0x1821eee70
		Virtual Method Slot: 48

	Method: ClothActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAD420
		Ram Offset 0x181fae020
		Virtual Method Slot: 49

	Method: UserFlag:
		Accessibility: Family
		Return Type: System.UInt32
		File Offset 0x021EF7B0
		Ram Offset 0x1821f03b0
		Virtual Method Slot: 52

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x01531650
		Ram Offset 0x181532250
		Virtual Method Slot: 53

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x021EF7C0
		Ram Offset 0x1821f03c0
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x021EF830
		Ram Offset 0x1821f0430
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
		File Offset 0x021EE6F0
		Ram Offset 0x1821ef2f0
		Virtual Method Slot: 57

	Method: GetMeshData:
		Accessibility: Family
		Return Type: MagicaCloth.MeshData
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 58

	Method: WorkerInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EFAE0
		Ram Offset 0x1821f06e0
		Virtual Method Slot: 59

	Method: SetDeformerUseVertex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EF6E0
		Ram Offset 0x1821f02e0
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
		File Offset 0x021EE230
		Ram Offset 0x1821eee30
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021EF1B0
		Ram Offset 0x1821efdb0
		Virtual Method Slot: 34

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CAA90
		Ram Offset 0x1800cb690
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
		File Offset 0x021EE450
		Ram Offset 0x1821ef050
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x021EF8E0
		Ram Offset 0x1821f04e0
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x021EE9C0
		Ram Offset 0x1821ef5c0
		Virtual Method Slot: 39

	Method: VerifyDeformer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021EF270
		Ram Offset 0x1821efe70
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x021EE7A0
		Ram Offset 0x1821ef3a0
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
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 43

	Method: GetSelectionList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 44

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x021EE5C0
		Ram Offset 0x1821ef1c0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x021EE4B0
		Ram Offset 0x1821ef0b0
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetParams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021EF310
		Ram Offset 0x1821eff10
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB64A0
		Ram Offset 0x181fb70a0
		Virtual Method Slot: 65535
