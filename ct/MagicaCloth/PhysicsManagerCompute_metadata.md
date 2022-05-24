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
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_ClampPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClampPositionConstraint
			Default Value: 
	Method: get_ClampDistance:
		Accessibility: Public
		Return Type: MagicaCloth.ClampDistanceConstraint
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_ClampDistance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClampDistanceConstraint
			Default Value: 
	Method: get_ClampRotation:
		Accessibility: Public
		Return Type: MagicaCloth.ClampRotationConstraint
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_ClampRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ClampRotationConstraint
			Default Value: 
	Method: get_Spring:
		Accessibility: Public
		Return Type: MagicaCloth.SpringConstraint
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 65535

	Method: set_Spring:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81B80
		Ram Offset 0x180c82d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.SpringConstraint
			Default Value: 
	Method: get_RestoreDistance:
		Accessibility: Public
		Return Type: MagicaCloth.RestoreDistanceConstraint
		File Offset 0x00C71F10
		Ram Offset 0x180c73110
		Virtual Method Slot: 65535

	Method: set_RestoreDistance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81B90
		Ram Offset 0x180c82d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.RestoreDistanceConstraint
			Default Value: 
	Method: get_RestoreRotation:
		Accessibility: Public
		Return Type: MagicaCloth.RestoreRotationConstraint
		File Offset 0x00C74560
		Ram Offset 0x180c75760
		Virtual Method Slot: 65535

	Method: set_RestoreRotation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81F90
		Ram Offset 0x180c83190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.RestoreRotationConstraint
			Default Value: 
	Method: get_TriangleBend:
		Accessibility: Public
		Return Type: MagicaCloth.TriangleBendConstraint
		File Offset 0x00C71F20
		Ram Offset 0x180c73120
		Virtual Method Slot: 65535

	Method: set_TriangleBend:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82C60
		Ram Offset 0x180c83e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.TriangleBendConstraint
			Default Value: 
	Method: get_Collision:
		Accessibility: Public
		Return Type: MagicaCloth.ColliderCollisionConstraint
		File Offset 0x00C71F30
		Ram Offset 0x180c73130
		Virtual Method Slot: 65535

	Method: set_Collision:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C829D0
		Ram Offset 0x180c83bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ColliderCollisionConstraint
			Default Value: 
	Method: get_Penetration:
		Accessibility: Public
		Return Type: MagicaCloth.PenetrationConstraint
		File Offset 0x00C829B0
		Ram Offset 0x180c83bb0
		Virtual Method Slot: 65535

	Method: set_Penetration:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82870
		Ram Offset 0x180c83a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.PenetrationConstraint
			Default Value: 
	Method: get_ColliderExtrusion:
		Accessibility: Public
		Return Type: MagicaCloth.ColliderExtrusionConstraint
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 65535

	Method: set_ColliderExtrusion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C829F0
		Ram Offset 0x180c83bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.ColliderExtrusionConstraint
			Default Value: 
	Method: get_RenderMeshWorker:
		Accessibility: Public
		Return Type: MagicaCloth.RenderMeshWorker
		File Offset 0x00C829A0
		Ram Offset 0x180c83ba0
		Virtual Method Slot: 65535

	Method: set_RenderMeshWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C829E0
		Ram Offset 0x180c83be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.RenderMeshWorker
			Default Value: 
	Method: get_VirtualMeshWorker:
		Accessibility: Public
		Return Type: MagicaCloth.VirtualMeshWorker
		File Offset 0x00C82570
		Ram Offset 0x180c83770
		Virtual Method Slot: 65535

	Method: set_VirtualMeshWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82DE0
		Ram Offset 0x180c83fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.VirtualMeshWorker
			Default Value: 
	Method: get_MeshParticleWorker:
		Accessibility: Public
		Return Type: MagicaCloth.MeshParticleWorker
		File Offset 0x00C82C00
		Ram Offset 0x180c83e00
		Virtual Method Slot: 65535

	Method: set_MeshParticleWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82B20
		Ram Offset 0x180c83d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MeshParticleWorker
			Default Value: 
	Method: get_SpringMeshWorker:
		Accessibility: Public
		Return Type: MagicaCloth.SpringMeshWorker
		File Offset 0x00C82BF0
		Ram Offset 0x180c83df0
		Virtual Method Slot: 65535

	Method: set_SpringMeshWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82C50
		Ram Offset 0x180c83e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.SpringMeshWorker
			Default Value: 
	Method: get_AdjustRotationWorker:
		Accessibility: Public
		Return Type: MagicaCloth.AdjustRotationWorker
		File Offset 0x00C71ED0
		Ram Offset 0x180c730d0
		Virtual Method Slot: 65535

	Method: set_AdjustRotationWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C86410
		Ram Offset 0x180c87610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.AdjustRotationWorker
			Default Value: 
	Method: get_LineWorker:
		Accessibility: Public
		Return Type: MagicaCloth.LineWorker
		File Offset 0x00C71EE0
		Ram Offset 0x180c730e0
		Virtual Method Slot: 65535

	Method: set_LineWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C864B0
		Ram Offset 0x180c876b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.LineWorker
			Default Value: 
	Method: get_TriangleWorker:
		Accessibility: Public
		Return Type: MagicaCloth.TriangleWorker
		File Offset 0x00C87A30
		Ram Offset 0x180c88c30
		Virtual Method Slot: 65535

	Method: set_TriangleWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C85D10
		Ram Offset 0x180c86f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.TriangleWorker
			Default Value: 
	Method: get_SamplerWriteMesh:
		Accessibility: Public
		Return Type: UnityEngine.Profiling.CustomSampler
		File Offset 0x00C87940
		Ram Offset 0x180c88b40
		Virtual Method Slot: 65535

	Method: set_SamplerWriteMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C87740
		Ram Offset 0x180c88940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Profiling.CustomSampler
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C99A0
		Ram Offset 0x1836caba0
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CA2C0
		Ram Offset 0x1836cb4c0
		Virtual Method Slot: 6

	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CAA80
		Ram Offset 0x1836cbc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: UpdateRestoreBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CBE70
		Ram Offset 0x1836cd070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: updateMode
			Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
			Default Value: 
	Method: UpdateReadBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CBD80
		Ram Offset 0x1836ccf80
		Virtual Method Slot: 65535

	Method: UpdateReadBoneScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: UpdateTeamAlways:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CCCF0
		Ram Offset 0x1836cdef0
		Virtual Method Slot: 65535

	Method: UpdateStartSimulation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CC0B0
		Ram Offset 0x1836cd2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: update
			Type: MagicaCloth.UpdateTimeManager
			Default Value: 
	Method: UpdateCompleteSimulation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CAD40
		Ram Offset 0x1836cbf40
		Virtual Method Slot: 65535

	Method: UpdateWriteBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CCD30
		Ram Offset 0x1836cdf30
		Virtual Method Slot: 65535

	Method: UpdateWriteMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CCD80
		Ram Offset 0x1836cdf80
		Virtual Method Slot: 65535

	Method: UpdateReadWriteBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CBDE0
		Ram Offset 0x1836ccfe0
		Virtual Method Slot: 65535

	Method: UpdateSyncBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CCB60
		Ram Offset 0x1836cdd60
		Virtual Method Slot: 65535

	Method: UpdateSwapBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CC7E0
		Ram Offset 0x1836cd9e0
		Virtual Method Slot: 65535

	Method: get_MasterJob:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x02BC85F0
		Ram Offset 0x182bc97f0
		Virtual Method Slot: 65535

	Method: set_MasterJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CCFE0
		Ram Offset 0x1836ce1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: InitJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CA510
		Ram Offset 0x1836cb710
		Virtual Method Slot: 65535

	Method: ScheduleJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CAD30
		Ram Offset 0x1836cbf30
		Virtual Method Slot: 65535

	Method: CompleteJob:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C9970
		Ram Offset 0x1836cab70
		Virtual Method Slot: 65535

	Method: get_SwapIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036CCFD0
		Ram Offset 0x1836ce1d0
		Virtual Method Slot: 65535

	Method: UpdatePhysics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036CAD80
		Ram Offset 0x1836cbf80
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
		File Offset 0x036CA530
		Ram Offset 0x1836cb730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: updateDeltaTime
			Type: System.Single
			Default Value: 
	Method: WarmupWorker:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036CCE30
		Ram Offset 0x1836ce030
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CCF00
		Ram Offset 0x1836ce100
		Virtual Method Slot: 65535
