Type: MagicaCloth.ClothData:
	Base Class: 
		MagicaCloth.ShareDataObject

	Interfaces:

	Nested Types:
		MagicaCloth.ClothData/RestoreDistanceWork
		MagicaCloth.ClothData/VertexInfo
		MagicaCloth.ClothData/<>c
		MagicaCloth.ClothData/<>c__DisplayClass89_0
		MagicaCloth.ClothData/<>c__DisplayClass90_0
		MagicaCloth.ClothData/<>c__DisplayClass94_0

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: VertexFlag_End
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 65536

	Static Field: VertexFlag_TriangleRotation
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 131072

	Field: useVertexList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: selectionData
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: maxLevel
		Type: System.UInt32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: vertexFlagLevelList
		Type: System.Collections.Generic.List`1<System.UInt32>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: vertexDepthList
		Type: System.Collections.Generic.List`1<System.Single>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: rootList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: parentList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: structDistanceDataList
		Type: MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: structDistanceReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: bendDistanceDataList
		Type: MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: bendDistanceReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: nearDistanceDataList
		Type: MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: nearDistanceReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: rootDistanceDataList
		Type: MagicaCloth.ClampDistanceConstraint/ClampDistanceData[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: rootDistanceReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: clampDistance2DataList
		Type: MagicaCloth.ClampDistance2Constraint/ClampDistance2Data[]
		Offset in Defining Type: 0x98
		Has Default: False

	Field: clampDistance2RootInfoList
		Type: MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo[]
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: restoreRotationDataList
		Type: MagicaCloth.RestoreRotationConstraint/RotationData[]
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: restoreRotationReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: clampRotationDataList
		Type: MagicaCloth.ClampRotationConstraint/ClampRotationData[]
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: clampRotationRootInfoList
		Type: MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo[]
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: adjustRotationDataList
		Type: MagicaCloth.AdjustRotationWorker/AdjustRotationData[]
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: triangleBendDataList
		Type: MagicaCloth.TriangleBendConstraint/TriangleBendData[]
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: triangleBendReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: triangleBendWriteBufferCount
		Type: System.Int32
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: volumeDataList
		Type: MagicaCloth.VolumeConstraint/VolumeData[]
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: volumeReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: volumeWriteBufferCount
		Type: System.Int32
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: lineRotationDataList
		Type: MagicaCloth.LineWorker/LineRotationData[]
		Offset in Defining Type: 0x100
		Has Default: False

	Field: lineRotationRootInfoList
		Type: MagicaCloth.LineWorker/LineRotationRootInfo[]
		Offset in Defining Type: 0x108
		Has Default: False

	Field: triangleRotationDataList
		Type: MagicaCloth.TriangleWorker/TriangleRotationData[]
		Offset in Defining Type: 0x110
		Has Default: False

	Field: triangleRotationIndexList
		Type: System.Int32[]
		Offset in Defining Type: 0x118
		Has Default: False

	Field: edgeCollisionDataList
		Type: MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData[]
		Offset in Defining Type: 0x120
		Has Default: False

	Field: edgeCollisionReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0x128
		Has Default: False

	Field: edgeCollisionWriteBufferCount
		Type: System.Int32
		Offset in Defining Type: 0x130
		Has Default: False

	Field: penetrationDataList
		Type: MagicaCloth.PenetrationConstraint/PenetrationData[]
		Offset in Defining Type: 0x138
		Has Default: False

	Field: penetrationReferenceList
		Type: MagicaCloth.ReferenceDataIndex[]
		Offset in Defining Type: 0x140
		Has Default: False

	Field: penetrationMode
		Type: MagicaCloth.ClothParams/PenetrationMode
		Offset in Defining Type: 0x148
		Has Default: False

	Field: initScale
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x14C
		Has Default: False

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6A210
		Ram Offset 0x183c6b410
		Virtual Method Slot: 9

	Method: get_VertexUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CB00
		Ram Offset 0x183c6dd00
		Virtual Method Slot: 65535

	Method: get_StructDistanceConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CAB0
		Ram Offset 0x183c6dcb0
		Virtual Method Slot: 65535

	Method: get_BendDistanceConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6C990
		Ram Offset 0x183c6db90
		Virtual Method Slot: 65535

	Method: get_NearDistanceConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CA60
		Ram Offset 0x183c6dc60
		Virtual Method Slot: 65535

	Method: get_ClampDistanceConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6C9C0
		Ram Offset 0x183c6dbc0
		Virtual Method Slot: 65535

	Method: get_ClampDistance2ConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6C9A0
		Ram Offset 0x183c6dba0
		Virtual Method Slot: 65535

	Method: get_RestoreRotationConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CA90
		Ram Offset 0x183c6dc90
		Virtual Method Slot: 65535

	Method: get_ClampRotationConstraintDataCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6C9E0
		Ram Offset 0x183c6dbe0
		Virtual Method Slot: 65535

	Method: get_ClampRotationConstraintRootCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CA00
		Ram Offset 0x183c6dc00
		Virtual Method Slot: 65535

	Method: get_AdjustRotationConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6C970
		Ram Offset 0x183c6db70
		Virtual Method Slot: 65535

	Method: get_TriangleBendConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CAC0
		Ram Offset 0x183c6dcc0
		Virtual Method Slot: 65535

	Method: get_EdgeCollisionConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CA20
		Ram Offset 0x183c6dc20
		Virtual Method Slot: 65535

	Method: get_VolumeConstraintCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CB40
		Ram Offset 0x183c6dd40
		Virtual Method Slot: 65535

	Method: get_LineRotationWorkerCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CA40
		Ram Offset 0x183c6dc40
		Virtual Method Slot: 65535

	Method: get_TriangleRotationWorkerCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CAE0
		Ram Offset 0x183c6dce0
		Virtual Method Slot: 65535

	Method: get_PenetrationCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6CA70
		Ram Offset 0x183c6dc70
		Virtual Method Slot: 65535

	Method: IsInvalidVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6C1E0
		Ram Offset 0x183c6d3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsFixedVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6C0B0
		Ram Offset 0x183c6d2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsMoveVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6C310
		Ram Offset 0x183c6d510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsExtendVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6BFF0
		Ram Offset 0x183c6d1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsLastLevel:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6C2A0
		Ram Offset 0x183c6d4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsFlag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C6C170
		Ram Offset 0x183c6d370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
	Method: SetFlag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6C480
		Ram Offset 0x183c6d680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
	Method: GetLevel:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C6A6E0
		Ram Offset 0x183c6b8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D89FF0
		Ram Offset 0x180d8b1f0
		Virtual Method Slot: 10

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03C6C6B0
		Ram Offset 0x183c6d8b0
		Virtual Method Slot: 11

	Method: CreateData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C696B0
		Ram Offset 0x183c6a8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
		Parameter 1:
			Name: clothParams
			Type: MagicaCloth.ClothParams
			Default Value: 
		Parameter 2:
			Name: teamData
			Type: MagicaCloth.PhysicsTeamData
			Default Value: 
		Parameter 3:
			Name: meshData
			Type: MagicaCloth.MeshData
			Default Value: 
		Parameter 4:
			Name: editMesh
			Type: MagicaCloth.IEditorMesh
			Default Value: 
		Parameter 5:
			Name: selData
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 6:
			Name: extensionAction
			Type: System.Action`7<System.Collections.Generic.List`1<System.Int32>, System.Collections.Generic.List`1<System.Int32>, System.Collections.Generic.List`1<UnityEngine.Vector3>, System.Collections.Generic.List`1<UnityEngine.Vector3>, System.Collections.Generic.List`1<UnityEngine.Vector3>, System.Collections.Generic.List`1<System.Int32>, System.Collections.Generic.List`1<System.Int32>>
			Default Value: 
	Method: CreateVertexData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03C69A60
		Ram Offset 0x183c6ac60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vertexCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: lineList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 2:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: CreateConstraintData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03C626F0
		Ram Offset 0x183c638f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
		Parameter 1:
			Name: clothParams
			Type: MagicaCloth.ClothParams
			Default Value: 
		Parameter 2:
			Name: teamData
			Type: MagicaCloth.PhysicsTeamData
			Default Value: 
		Parameter 3:
			Name: vertexCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 5:
			Name: wnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 6:
			Name: wtanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 7:
			Name: lineList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
		Parameter 8:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: SortTetra:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03C6C510
		Ram Offset 0x183c6d710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: v1
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v2
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: v3
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: meshVertexDepthList
			Type: System.Collections.Generic.List`1<System.Single>
			Default Value: 
	Method: CheckTetraDirection:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03C62270
		Ram Offset 0x183c63470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: v1
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v2
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: v3
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: trianglePackSet
			Type: System.Collections.Generic.HashSet`1<System.UInt64>
			Default Value: 
		Parameter 5:
			Name: meshVertexDepthList
			Type: System.Collections.Generic.List`1<System.Single>
			Default Value: 
	Method: CalcTriangleBendRestAngle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03C61EF0
		Ram Offset 0x183c630f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p0
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: p1
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: p2
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: p3
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 4:
			Name: restAngle
			Type: System.Single
			Default Value: 
	Method: RestTriangleVertex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x03C6C3D0
		Ram Offset 0x183c6d5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tindex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: v0
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v1
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: triangleList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: GetMeshVertexDepthList:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.Single>
		File Offset 0x03C6A740
		Ram Offset 0x183c6b940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vertexCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: depthList
			Type: System.Collections.Generic.List`1<System.Single>
			Default Value: 
	Method: GetUseParentVertexList:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03C6A860
		Ram Offset 0x183c6ba60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vertexCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vlink
			Type: System.Collections.Generic.List`1<System.Collections.Generic.HashSet`1<System.Int32>>
			Default Value: 
		Parameter 2:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 3:
			Name: depthList
			Type: System.Collections.Generic.List`1<System.Single>
			Default Value: 
	Method: GetUseRootVertexList:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03C6BC90
		Ram Offset 0x183c6ce90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentVertexList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: GetUseVertexInfoList:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ClothData/VertexInfo>
		File Offset 0x03C6BDD0
		Ram Offset 0x183c6cfd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentVertexList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: GetUseRootLineList:
		Accessibility: Private
		Return Type: System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>
		File Offset 0x03C6B770
		Ram Offset 0x183c6c970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parentVertexList
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C6C7E0
		Ram Offset 0x183c6d9e0
		Virtual Method Slot: 65535
