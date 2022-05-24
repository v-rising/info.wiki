Type: MagicaCloth.MagicaVirtualDeformer:
	Base Class: 
		MagicaCloth.CoreComponent

	Interfaces:

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: ERR_DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Field: deformer
		Type: MagicaCloth.VirtualMeshDeformer
		Offset in Defining Type: 0x38
		Has Default: False

	Field: deformerHash
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: deformerVersion
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: <cullModeCash>k__BackingField
		Type: MagicaCloth.PhysicsTeam/TeamCullingMode
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_cullModeCash:
		Accessibility: Assembly
		Return Type: MagicaCloth.PhysicsTeam/TeamCullingMode
		File Offset 0x006138D0
		Ram Offset 0x1806144d0
		Virtual Method Slot: 65535

	Method: set_cullModeCash:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019FFF60
		Ram Offset 0x181a00b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.PhysicsTeam/TeamCullingMode
			Default Value: 
	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x021F3F40
		Ram Offset 0x1821f4b40
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x021F29D0
		Ram Offset 0x1821f35d0
		Virtual Method Slot: 18

	Method: get_Deformer:
		Accessibility: Public
		Return Type: MagicaCloth.VirtualMeshDeformer
		File Offset 0x021F3500
		Ram Offset 0x1821f4100
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F4360
		Ram Offset 0x1821f4f60
		Virtual Method Slot: 23

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F4300
		Ram Offset 0x1821f4f00
		Virtual Method Slot: 24

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F2E80
		Ram Offset 0x1821f3a80
		Virtual Method Slot: 25

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F2BB0
		Ram Offset 0x1821f37b0
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F2DE0
		Ram Offset 0x1821f39e0
		Virtual Method Slot: 27

	Method: LinkRenderDeformerStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021F4150
		Ram Offset 0x1821f4d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ChangeUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F3C20
		Ram Offset 0x1821f4820
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: UpdateCullingMode:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x021F4410
		Ram Offset 0x1821f5010
		Virtual Method Slot: 33

		Parameter 0:
			Name: caller
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021F42A0
		Ram Offset 0x1821f4ea0
		Virtual Method Slot: 34

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 36

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F2730
		Ram Offset 0x1821f3330
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x021F48D0
		Ram Offset 0x1821f54d0
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x021F2B40
		Ram Offset 0x1821f3740
		Virtual Method Slot: 39

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F43B0
		Ram Offset 0x1821f4fb0
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x021F2A70
		Ram Offset 0x1821f3670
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
		File Offset 0x021F2AF0
		Ram Offset 0x1821f36f0
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x021F2A20
		Ram Offset 0x1821f3620
		Virtual Method Slot: 43

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x021F3F50
		Ram Offset 0x1821f4b50
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x021F3EA0
		Ram Offset 0x1821f4aa0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x021F3D20
		Ram Offset 0x1821f4920
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021F4970
		Ram Offset 0x1821f5570
		Virtual Method Slot: 65535
