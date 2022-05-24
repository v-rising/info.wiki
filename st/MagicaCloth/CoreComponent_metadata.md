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
		File Offset 0x01FA0B90
		Ram Offset 0x181fa1790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: get_Status:
		Accessibility: Public
		Return Type: MagicaCloth.RuntimeStatus
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: get_IsVisible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A47C10
		Ram Offset 0x181a48810
		Virtual Method Slot: 65535

	Method: set_IsVisible:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A47C30
		Ram Offset 0x181a48830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsCalculate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FA0DE0
		Ram Offset 0x181fa19e0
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
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: get_SaveDataVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DA8170
		Ram Offset 0x180da8d70
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FA0CA0
		Ram Offset 0x181fa18a0
		Virtual Method Slot: 19

	Method: OnEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF79D0
		Ram Offset 0x181bf85d0
		Virtual Method Slot: 20

	Method: OnDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF7940
		Ram Offset 0x181bf8540
		Virtual Method Slot: 21

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FA0A00
		Ram Offset 0x181fa1600
		Virtual Method Slot: 22

	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA07C0
		Ram Offset 0x181fa13c0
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
		File Offset 0x01FA0AD0
		Ram Offset 0x181fa16d0
		Virtual Method Slot: 28

	Method: OnDisconnectedStatus:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FA0AB0
		Ram Offset 0x181fa16b0
		Virtual Method Slot: 29

	Method: SetUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0BA0
		Ram Offset 0x181fa17a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ActiveUseUnityPhysics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA0530
		Ram Offset 0x181fa1130
		Virtual Method Slot: 65535

	Method: InactiveUseUnityPhysics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA07A0
		Ram Offset 0x181fa13a0
		Virtual Method Slot: 65535

	Method: ChangeUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: IsUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x01FA09F0
		Ram Offset 0x181fa15f0
		Virtual Method Slot: 65535

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x01FA0650
		Ram Offset 0x181fa1250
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
		File Offset 0x01FA0C60
		Ram Offset 0x181fa1860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: UpdateCullingMode:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 33

		Parameter 0:
			Name: Caller
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x01FA0CB0
		Ram Offset 0x181fa18b0
		Virtual Method Slot: 37

	Method: VerityDataVersion:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01FA0D30
		Ram Offset 0x181fa1930
		Virtual Method Slot: 65535

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0610
		Ram Offset 0x181fa1210
		Virtual Method Slot: 38

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FA0770
		Ram Offset 0x181fa1370
		Virtual Method Slot: 39

	Method: ChangeAvatar:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0560
		Ram Offset 0x181fa1160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FA06F0
		Ram Offset 0x181fa12f0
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
		File Offset 0x01FA0730
		Ram Offset 0x181fa1330
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FA06B0
		Ram Offset 0x181fa12b0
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

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FA0D70
		Ram Offset 0x181fa1970
		Virtual Method Slot: 65535

	Method: <Init>b__24_0:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 65535
