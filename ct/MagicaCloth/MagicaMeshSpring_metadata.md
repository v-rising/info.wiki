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
		File Offset 0x03D37E10
		Ram Offset 0x183d39010
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D37E20
		Ram Offset 0x183d39020
		Virtual Method Slot: 18

	Method: get_Deformer:
		Accessibility: Public
		Return Type: MagicaCloth.VirtualMeshDeformer
		File Offset 0x03D39720
		Ram Offset 0x183d3a920
		Virtual Method Slot: 65535

	Method: get_SpringData:
		Accessibility: Public
		Return Type: MagicaCloth.SpringData
		File Offset 0x00F663B0
		Ram Offset 0x180f675b0
		Virtual Method Slot: 65535

	Method: get_UseVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D397E0
		Ram Offset 0x183d3a9e0
		Virtual Method Slot: 65535

	Method: get_CenterTransform:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x00C87A20
		Ram Offset 0x180c88c20
		Virtual Method Slot: 65535

	Method: set_CenterTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C87760
		Ram Offset 0x180c88960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_DirectionAxis:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaMeshSpring/Axis
		File Offset 0x03D397D0
		Ram Offset 0x183d3a9d0
		Virtual Method Slot: 65535

	Method: set_DirectionAxis:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D39870
		Ram Offset 0x183d3aa70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MagicaMeshSpring/Axis
			Default Value: 
	Method: get_CenterTransformDirection:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x03D39540
		Ram Offset 0x183d3a740
		Virtual Method Slot: 65535

	Method: GetDeformerData:
		Accessibility: Public
		Return Type: MagicaCloth.SpringData/DeformerData
		File Offset 0x03D37EB0
		Ram Offset 0x183d390b0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D38EA0
		Ram Offset 0x183d3a0a0
		Virtual Method Slot: 46

	Method: OnValidate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B1C180
		Ram Offset 0x183b1d380
		Virtual Method Slot: 47

	Method: ClothInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D37A50
		Ram Offset 0x183d38c50
		Virtual Method Slot: 48

	Method: ClothActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B19C70
		Ram Offset 0x183b1ae70
		Virtual Method Slot: 49

	Method: UserFlag:
		Accessibility: Family
		Return Type: System.UInt32
		File Offset 0x03D38F90
		Ram Offset 0x183d3a190
		Virtual Method Slot: 52

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x00C87A20
		Ram Offset 0x180c88c20
		Virtual Method Slot: 53

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x03D38FA0
		Ram Offset 0x183d3a1a0
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x03D39010
		Ram Offset 0x183d3a210
		Virtual Method Slot: 55

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsRequiresDeformer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 56

	Method: GetDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.BaseMeshDeformer
		File Offset 0x03D37ED0
		Ram Offset 0x183d390d0
		Virtual Method Slot: 57

	Method: GetMeshData:
		Accessibility: Family
		Return Type: MagicaCloth.MeshData
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 58

	Method: WorkerInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D392C0
		Ram Offset 0x183d3a4c0
		Virtual Method Slot: 59

	Method: SetDeformerUseVertex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D38EC0
		Ram Offset 0x183d3a0c0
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
		File Offset 0x03D37A10
		Ram Offset 0x183d38c10
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D38990
		Ram Offset 0x183d39b90
		Virtual Method Slot: 34

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D89FF0
		Ram Offset 0x180d8b1f0
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CA7920
		Ram Offset 0x180ca8b20
		Virtual Method Slot: 36

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D37C30
		Ram Offset 0x183d38e30
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03D390C0
		Ram Offset 0x183d3a2c0
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D381A0
		Ram Offset 0x183d393a0
		Virtual Method Slot: 39

	Method: VerifyDeformer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D38A50
		Ram Offset 0x183d39c50
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D37F80
		Ram Offset 0x183d39180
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
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 43

	Method: GetSelectionList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 44

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x03D37DA0
		Ram Offset 0x183d38fa0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x03D37C90
		Ram Offset 0x183d38e90
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetParams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D38AF0
		Ram Offset 0x183d39cf0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B22CF0
		Ram Offset 0x183b23ef0
		Virtual Method Slot: 65535
