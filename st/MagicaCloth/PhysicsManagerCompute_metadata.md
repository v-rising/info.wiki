Type: MagicaCloth.PhysicsManagerCompute:
	Base Class: 
		MagicaCloth.PhysicsManagerAccess

	Interfaces:

	Nested Types:
		MagicaCloth.PhysicsManagerCompute/ForceAndVelocityJob
		MagicaCloth.PhysicsManagerCompute/FixPositionJob
		MagicaCloth.PhysicsManagerCompute/PostUpdatePhysicsJob

	Field: solverIteration
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: constraints
		Type: System.Collections.Generic.List`1<MagicaCloth.PhysicsManagerConstraint>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <ClampPosition>k__BackingField
		Type: MagicaCloth.ClampPositionConstraint
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <ClampDistance>k__BackingField
		Type: MagicaCloth.ClampDistanceConstraint
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <ClampRotation>k__BackingField
		Type: MagicaCloth.ClampRotationConstraint
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <Spring>k__BackingField
		Type: MagicaCloth.SpringConstraint
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <RestoreDistance>k__BackingField
		Type: MagicaCloth.RestoreDistanceConstraint
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <RestoreRotation>k__BackingField
		Type: MagicaCloth.RestoreRotationConstraint
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <TriangleBend>k__BackingField
		Type: MagicaCloth.TriangleBendConstraint
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <Collision>k__BackingField
		Type: MagicaCloth.ColliderCollisionConstraint
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <Penetration>k__BackingField
		Type: MagicaCloth.PenetrationConstraint
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <ColliderExtrusion>k__BackingField
		Type: MagicaCloth.ColliderExtrusionConstraint
		Offset in Defining Type: 0x70
		Has Default: False

	Field: workers
		Type: System.Collections.Generic.List`1<MagicaCloth.PhysicsManagerWorker>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <RenderMeshWorker>k__BackingField
		Type: MagicaCloth.RenderMeshWorker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <VirtualMeshWorker>k__BackingField
		Type: MagicaCloth.VirtualMeshWorker
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <MeshParticleWorker>k__BackingField
		Type: MagicaCloth.MeshParticleWorker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <SpringMeshWorker>k__BackingField
		Type: MagicaCloth.SpringMeshWorker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <AdjustRotationWorker>k__BackingField
		Type: MagicaCloth.AdjustRotationWorker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <LineWorker>k__BackingField
		Type: MagicaCloth.LineWorker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <TriangleWorker>k__BackingField
		Type: MagicaCloth.TriangleWorker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: jobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: runMasterJob
		Type: System.Boolean
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: swapIndex
		Type: System.Int32
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: <SamplerWriteMesh>k__BackingField
		Type: UnityEngine.Profiling.CustomSampler
		Offset in Defining Type: 0xD0
		Has Default: False

	Method: get_ClampPosition:
		Accessibility: Public
		Return Type: MagicaCloth.ClampPositionConstraint
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: set_ClampPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879270
		Ram Offset 0x180879e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClampPositionConstraint
			Default Value: 
	Method: get_ClampDistance:
		Accessibility: Public
		Return Type: MagicaCloth.ClampDistanceConstraint
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_ClampDistance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClampDistanceConstraint
			Default Value: 
	Method: get_ClampRotation:
		Accessibility: Public
		Return Type: MagicaCloth.ClampRotationConstraint
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_ClampRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClampRotationConstraint
			Default Value: 
	Method: get_Spring:
		Accessibility: Public
		Return Type: MagicaCloth.SpringConstraint
		File Offset 0x0010D660
		Ram Offset 0x18010e260
		Virtual Method Slot: 65535

	Method: set_Spring:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E930
		Ram Offset 0x18087f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.SpringConstraint
			Default Value: 
	Method: get_RestoreDistance:
		Accessibility: Public
		Return Type: MagicaCloth.RestoreDistanceConstraint
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 65535

	Method: set_RestoreDistance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E8E0
		Ram Offset 0x18087f4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.RestoreDistanceConstraint
			Default Value: 
	Method: get_RestoreRotation:
		Accessibility: Public
		Return Type: MagicaCloth.RestoreRotationConstraint
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: set_RestoreRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E920
		Ram Offset 0x18087f520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.RestoreRotationConstraint
			Default Value: 
	Method: get_TriangleBend:
		Accessibility: Public
		Return Type: MagicaCloth.TriangleBendConstraint
		File Offset 0x0087E890
		Ram Offset 0x18087f490
		Virtual Method Slot: 65535

	Method: set_TriangleBend:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E900
		Ram Offset 0x18087f500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.TriangleBendConstraint
			Default Value: 
	Method: get_Collision:
		Accessibility: Public
		Return Type: MagicaCloth.ColliderCollisionConstraint
		File Offset 0x0010D680
		Ram Offset 0x18010e280
		Virtual Method Slot: 65535

	Method: set_Collision:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E8B0
		Ram Offset 0x18087f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ColliderCollisionConstraint
			Default Value: 
	Method: get_Penetration:
		Accessibility: Public
		Return Type: MagicaCloth.PenetrationConstraint
		File Offset 0x0087E8A0
		Ram Offset 0x18087f4a0
		Virtual Method Slot: 65535

	Method: set_Penetration:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E910
		Ram Offset 0x18087f510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.PenetrationConstraint
			Default Value: 
	Method: get_ColliderExtrusion:
		Accessibility: Public
		Return Type: MagicaCloth.ColliderExtrusionConstraint
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: set_ColliderExtrusion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014E88B0
		Ram Offset 0x1814e94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ColliderExtrusionConstraint
			Default Value: 
	Method: get_RenderMeshWorker:
		Accessibility: Public
		Return Type: MagicaCloth.RenderMeshWorker
		File Offset 0x007E7FA0
		Ram Offset 0x1807e8ba0
		Virtual Method Slot: 65535

	Method: set_RenderMeshWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011232B0
		Ram Offset 0x181123eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.RenderMeshWorker
			Default Value: 
	Method: get_VirtualMeshWorker:
		Accessibility: Public
		Return Type: MagicaCloth.VirtualMeshWorker
		File Offset 0x005DC520
		Ram Offset 0x1805dd120
		Virtual Method Slot: 65535

	Method: set_VirtualMeshWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED6CC0
		Ram Offset 0x180ed78c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.VirtualMeshWorker
			Default Value: 
	Method: get_MeshParticleWorker:
		Accessibility: Public
		Return Type: MagicaCloth.MeshParticleWorker
		File Offset 0x00ED6CB0
		Ram Offset 0x180ed78b0
		Virtual Method Slot: 65535

	Method: set_MeshParticleWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CCF5C0
		Ram Offset 0x180cd01c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MeshParticleWorker
			Default Value: 
	Method: get_SpringMeshWorker:
		Accessibility: Public
		Return Type: MagicaCloth.SpringMeshWorker
		File Offset 0x00D9C6B0
		Ram Offset 0x180d9d2b0
		Virtual Method Slot: 65535

	Method: set_SpringMeshWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018E0790
		Ram Offset 0x1818e1390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.SpringMeshWorker
			Default Value: 
	Method: get_AdjustRotationWorker:
		Accessibility: Public
		Return Type: MagicaCloth.AdjustRotationWorker
		File Offset 0x00D9BFF0
		Ram Offset 0x180d9cbf0
		Virtual Method Slot: 65535

	Method: set_AdjustRotationWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x019F2C90
		Ram Offset 0x1819f3890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.AdjustRotationWorker
			Default Value: 
	Method: get_LineWorker:
		Accessibility: Public
		Return Type: MagicaCloth.LineWorker
		File Offset 0x006138F0
		Ram Offset 0x1806144f0
		Virtual Method Slot: 65535

	Method: set_LineWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DA5450
		Ram Offset 0x180da6050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.LineWorker
			Default Value: 
	Method: get_TriangleWorker:
		Accessibility: Public
		Return Type: MagicaCloth.TriangleWorker
		File Offset 0x00CD07C0
		Ram Offset 0x180cd13c0
		Virtual Method Slot: 65535

	Method: set_TriangleWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018BB2D0
		Ram Offset 0x1818bbed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.TriangleWorker
			Default Value: 
	Method: get_SamplerWriteMesh:
		Accessibility: Public
		Return Type: UnityEngine.Profiling.CustomSampler
		File Offset 0x00824EE0
		Ram Offset 0x180825ae0
		Virtual Method Slot: 65535

	Method: set_SamplerWriteMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D824B0
		Ram Offset 0x180d830b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Profiling.CustomSampler
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFBD40
		Ram Offset 0x181bfc940
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFC660
		Ram Offset 0x181bfd260
		Virtual Method Slot: 6

	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFCE20
		Ram Offset 0x181bfda20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: UpdateRestoreBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFE210
		Ram Offset 0x181bfee10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: updateMode
			Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
			Default Value: 
	Method: UpdateReadBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFE120
		Ram Offset 0x181bfed20
		Virtual Method Slot: 65535

	Method: UpdateReadBoneScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: UpdateTeamAlways:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFF090
		Ram Offset 0x181bffc90
		Virtual Method Slot: 65535

	Method: UpdateStartSimulation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFE450
		Ram Offset 0x181bff050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: update
			Type: MagicaCloth.UpdateTimeManager
			Default Value: 
	Method: UpdateCompleteSimulation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFD0E0
		Ram Offset 0x181bfdce0
		Virtual Method Slot: 65535

	Method: UpdateWriteBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFF0D0
		Ram Offset 0x181bffcd0
		Virtual Method Slot: 65535

	Method: UpdateWriteMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFF120
		Ram Offset 0x181bffd20
		Virtual Method Slot: 65535

	Method: UpdateReadWriteBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFE180
		Ram Offset 0x181bfed80
		Virtual Method Slot: 65535

	Method: UpdateSyncBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFEF00
		Ram Offset 0x181bffb00
		Virtual Method Slot: 65535

	Method: UpdateSwapBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFEB80
		Ram Offset 0x181bff780
		Virtual Method Slot: 65535

	Method: get_MasterJob:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x011FECA0
		Ram Offset 0x1811ff8a0
		Virtual Method Slot: 65535

	Method: set_MasterJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFF380
		Ram Offset 0x181bfff80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: InitJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFC8B0
		Ram Offset 0x181bfd4b0
		Virtual Method Slot: 65535

	Method: ScheduleJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFD0D0
		Ram Offset 0x181bfdcd0
		Virtual Method Slot: 65535

	Method: CompleteJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFBD10
		Ram Offset 0x181bfc910
		Virtual Method Slot: 65535

	Method: get_SwapIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01BFF370
		Ram Offset 0x181bfff70
		Virtual Method Slot: 65535

	Method: UpdatePhysics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BFD120
		Ram Offset 0x181bfdd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: updateCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: runCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: updatePower
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: updateDeltaTime
			Type: System.Single
			Default Value: 
	Method: PostUpdatePhysics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BFC8D0
		Ram Offset 0x181bfd4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: updateDeltaTime
			Type: System.Single
			Default Value: 
	Method: WarmupWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BFF1D0
		Ram Offset 0x181bffdd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFF2A0
		Ram Offset 0x181bffea0
		Virtual Method Slot: 65535
