Type: MagicaCloth.CoreComponent:
	Base Class: 
		MagicaCloth.BaseComponent

	Interfaces:
		MagicaCloth.IShareDataObject
		MagicaCloth.IDataVerify
		MagicaCloth.IEditorMesh
		MagicaCloth.IEditorCloth
		MagicaCloth.IDataHash
		MagicaCloth.IBoneReplace

	Field: dataHash
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: dataVersion
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: status
		Type: MagicaCloth.RuntimeStatus
		Offset in Defining Type: 0x20
		Has Default: False

	Field: useUnityPhysicsCount
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: nowUseUnityPhysics
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: <IsVisible>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x2D
		Has Default: False

	Field: calculateValue
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Method: ReplaceComponentBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0D420
		Ram Offset 0x183b0e620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: get_Status:
		Accessibility: Public
		Return Type: MagicaCloth.RuntimeStatus
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: get_IsVisible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D3A120
		Ram Offset 0x180d3b320
		Virtual Method Slot: 65535

	Method: set_IsVisible:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3A140
		Ram Offset 0x180d3b340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsCalculate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00EB73B0
		Ram Offset 0x180eb85b0
		Virtual Method Slot: 65535

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 18

	Method: get_SaveDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: get_SaveDataVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D37F80
		Ram Offset 0x180d39180
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B0D530
		Ram Offset 0x183b0e730
		Virtual Method Slot: 19

	Method: OnEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C5670
		Ram Offset 0x1836c6870
		Virtual Method Slot: 20

	Method: OnDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C55E0
		Ram Offset 0x1836c67e0
		Virtual Method Slot: 21

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B0D290
		Ram Offset 0x183b0e490
		Virtual Method Slot: 22

	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0D050
		Ram Offset 0x183b0e250
		Virtual Method Slot: 65535

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 23

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 24

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 25

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 27

	Method: OnUpdateStatus:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B0D360
		Ram Offset 0x183b0e560
		Virtual Method Slot: 28

	Method: OnDisconnectedStatus:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B0D340
		Ram Offset 0x183b0e540
		Virtual Method Slot: 29

	Method: SetUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0D430
		Ram Offset 0x183b0e630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ActiveUseUnityPhysics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B0CDC0
		Ram Offset 0x183b0dfc0
		Virtual Method Slot: 65535

	Method: InactiveUseUnityPhysics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B0D030
		Ram Offset 0x183b0e230
		Virtual Method Slot: 65535

	Method: ChangeUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: IsUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x03B0D280
		Ram Offset 0x183b0e480
		Virtual Method Slot: 65535

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x03B0CEE0
		Ram Offset 0x183b0e0e0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: SetUserEnable:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B0D4F0
		Ram Offset 0x183b0e6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: UpdateCullingMode:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 33

		Parameter 0:
			Name: Caller
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 34

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 36

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03B0D540
		Ram Offset 0x183b0e740
		Virtual Method Slot: 37

	Method: VerityDataVersion:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03B0D5C0
		Ram Offset 0x183b0e7c0
		Virtual Method Slot: 65535

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0CEA0
		Ram Offset 0x183b0e0a0
		Virtual Method Slot: 38

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B0D000
		Ram Offset 0x183b0e200
		Virtual Method Slot: 39

	Method: ChangeAvatar:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0CDF0
		Ram Offset 0x183b0dff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B0CF80
		Ram Offset 0x183b0e180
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
		File Offset 0x03B0CFC0
		Ram Offset 0x183b0e1c0
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B0CF40
		Ram Offset 0x183b0e140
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

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B0D600
		Ram Offset 0x183b0e800
		Virtual Method Slot: 65535

	Method: <Init>b__24_0:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00C83980
		Ram Offset 0x180c84b80
		Virtual Method Slot: 65535
