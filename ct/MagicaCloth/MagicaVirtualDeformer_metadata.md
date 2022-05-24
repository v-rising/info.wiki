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
		File Offset 0x00C74630
		Ram Offset 0x180c75830
		Virtual Method Slot: 65535

	Method: set_cullModeCash:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C937D0
		Ram Offset 0x180c949d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.PhysicsTeam/TeamCullingMode
			Default Value: 
	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x03D3D700
		Ram Offset 0x183d3e900
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D3C190
		Ram Offset 0x183d3d390
		Virtual Method Slot: 18

	Method: get_Deformer:
		Accessibility: Public
		Return Type: MagicaCloth.VirtualMeshDeformer
		File Offset 0x03D3CCC0
		Ram Offset 0x183d3dec0
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3DB20
		Ram Offset 0x183d3ed20
		Virtual Method Slot: 23

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3DAC0
		Ram Offset 0x183d3ecc0
		Virtual Method Slot: 24

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3C640
		Ram Offset 0x183d3d840
		Virtual Method Slot: 25

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3C370
		Ram Offset 0x183d3d570
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3C5A0
		Ram Offset 0x183d3d7a0
		Virtual Method Slot: 27

	Method: LinkRenderDeformerStatus:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03D3D910
		Ram Offset 0x183d3eb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ChangeUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3D3E0
		Ram Offset 0x183d3e5e0
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: UpdateCullingMode:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03D3DBD0
		Ram Offset 0x183d3edd0
		Virtual Method Slot: 33

		Parameter 0:
			Name: caller
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03D3DA60
		Ram Offset 0x183d3ec60
		Virtual Method Slot: 34

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 36

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3BEF0
		Ram Offset 0x183d3d0f0
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03D3E090
		Ram Offset 0x183d3f290
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03D3C300
		Ram Offset 0x183d3d500
		Virtual Method Slot: 39

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3DB70
		Ram Offset 0x183d3ed70
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03D3C230
		Ram Offset 0x183d3d430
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
		File Offset 0x03D3C2B0
		Ram Offset 0x183d3d4b0
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03D3C1E0
		Ram Offset 0x183d3d3e0
		Virtual Method Slot: 43

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03D3D710
		Ram Offset 0x183d3e910
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x03D3D660
		Ram Offset 0x183d3e860
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x03D3D4E0
		Ram Offset 0x183d3e6e0
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D3E130
		Ram Offset 0x183d3f330
		Virtual Method Slot: 65535
