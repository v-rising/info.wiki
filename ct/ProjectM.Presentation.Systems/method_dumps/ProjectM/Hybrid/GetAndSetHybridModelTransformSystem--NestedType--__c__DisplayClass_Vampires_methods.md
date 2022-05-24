Type: <>c__DisplayClass_Vampires


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, UnityEngine.Transform transform, ProjectM.Hybrid.HybridModelAnimData& hybridModelAimData, ProjectM.Hybrid.HybridModel& hybridModel)

		T item = .Item
		  = .
		  = .
		  = .

		.CheckIfLocalToWorldMatrixIsValid()

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean = .HasComponent()

		if (boolean == False)

		    ProjectM.Network.LocalControlled item3 = .Item
		      = item3.
		      = item3.
		      = item3.
		else

		    ProjectM.Network.LocalControlled item4 = .Item
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = constant36
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = 
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = constant36
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = 
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = constant36
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = 
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = constant36
		    this._ComponentDataFromEntity_LocalControlled_2 = 
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = constant37
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = 
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = constant37
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = 
		      = item4.
		    this._ComponentDataFromEntity_LocalControlled_2 = constant37
		    this._ComponentDataFromEntity_LocalControlled_2 = 
		endif
        

		UnityEngine.Vector3 forward = .forward

		UnityEngine.Vector3 right = .right
		System.Single single = right.z

		System.Single single2 = UnityEngine.Vector3.Angle()

		System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean2 != False)
            goto INSN_1821FB7BD
        endif

		if (boolean2 != False)
            goto INSN_1821FB7A6
        endif

		if (boolean2 == False)
            goto INSN_1821FB7BD
        endif

		INSN_1821FB7A6:

		INSN_1821FB7BD:

		if (boolean2 == False)
            goto INSN_1821FB865
        endif

		[instruction error - managed method being called is null]
		  = boolean2.

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single3 = zero.z

		System.Boolean boolean3 = UnityEngine.Vector3.op_Equality()

		if (boolean3 == False)
            goto INSN_1821FB861
        endif

		[instruction error - managed method being called is null]
		  = boolean3.

		INSN_1821FB861:

		INSN_1821FB865:

		System.Single single4 = UnityEngine.Vector3.Angle()

		[instruction error - managed method being called is null]
		  = boolean3.

		System.Single single5 = UnityEngine.Vector3.Angle()

		[instruction error - managed method being called is null]
		  = boolean3.

		System.Single single6 = UnityEngine.Vector3.Angle()
		single2 = single6

		System.Single posNeg = .GetPosNeg()

		System.Single posNeg2 = .GetPosNeg()
		System.Single local51 = posNeg2 * -1
		System.Single local52 = posNeg * -1
		local51 = local52

		System.Single single7 = UnityEngine.Mathf.Clamp(local51, -70, 70) //(Single value, Single min, Single max)

		[instruction error - managed method being called is null]
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single posNeg3 = .GetPosNeg()

		System.Single single8 = UnityEngine.Mathf.Clamp(posNeg3, -70, 70) //(Single value, Single min, Single max)

		if (constant77 != 0)
            goto INSN_1821FBAA5
        endif

		INSN_1821FBAA5:

		if (constant77 == 0)
            goto INSN_1821FBAB9
        endif

		INSN_1821FBAB9:

		Unity.Core.TimeData time = .Time

		System.Single single9 = UnityEngine.Mathf.MoveTowards()

		System.Single single10 = UnityEngine.Mathf.Clamp(single9, -90, 90) //(Single value, Single min, Single max)
		hybridModelAimData.SoftChestAimAngle = single10

		ProjectM.VampireSecondaryAnimationHandler componentInChildren = transform.GetComponentInChildren<ProjectM.VampireSecondaryAnimationHandler>()
		ulong local71 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(componentInChildren, local71) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1821FBB7D
        endif

		INSN_1821FBB7D:

		UnityEngine.Animator componentInChildren2 = transform.GetComponentInChildren<UnityEngine.Animator>()

		System.Boolean boolean5 = .HasComponent()

		if (boolean5 == False)
            goto INSN_1821FBD11
        endif

		ProjectM.Mounter item5 = .Item
		ulong local83 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean6 = .Exists(local83) //(Entity entity)

		if (boolean6 == False)
            goto INSN_1821FBD11
        endif

		.Add(local83) //(T& value)
		System.Int64 local88 = 1
		System.Int32 boolMounting = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.BoolMounting

		componentInChildren2.SetBool(boolMounting, local88) //(Int32 id, Boolean value)
		return

		INSN_1821FBD11:
		System.Int32 boolMounting2 = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.BoolMounting

		[instruction error - managed method being called is null]

		Unity.Core.TimeData time2 = .Time
		System.Single deltaTime = time2.DeltaTime
		  = deltaTime * .

		System.Single single11 = UnityEngine.Mathf.MoveTowards()
		hybridModelAimData.SoftHeadAimAngle = single11
		deltaTime = single11
		System.Int32 floatLookAngle = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.FloatLookAngle

		[instruction error - managed method being called is null]
		System.Int32 floatTrueAbsoluteAngleToTarget = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.FloatTrueAbsoluteAngleToTarget

		[instruction error - managed method being called is null]
		System.Single local104 =  * 0.4
		System.Int32 floatChestTurnAngle = ProjectM.Hybrid.GetAndSetHybridModelTransformSystem.FloatChestTurnAngle

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single12 = zero2.z

		System.Boolean boolean7 = UnityEngine.Vector3.op_Inequality()

		if (boolean7 == False)
            goto INSN_1821FBE9D
        endif
		System.Single single13 = hybridModelAimData.LastDirection.z
		hybridModelAimData.DirectionalSnapshot.z = single13
		//UNKNOWN CLASS OFFSET READ HERE
		hybridModelAimData.BlendTime = constant155

		INSN_1821FBE9D:

		Unity.Mathematics.float3 forward2 = .Forward
		System.Single single14 = forward2.z

		[instruction error - managed method being called is null]
		  = single14.

		T item6 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		[instruction error - managed method being called is null]

		if (syncedEntityOrNull == 0)
            goto INSN_1821FBFB5
        endif

		ProjectM.PrefabGUID item7 = .Item
		System.Int64 local126 = 1

		INSN_1821FBFB5:
		System.Single blendTime = hybridModelAimData.BlendTime

		if (blendTime <= constant128)
            goto INSN_1821FC0EC
        endif

		if (local126 != 0)
            goto INSN_1821FC0C8
        endif
		System.Single single15 = hybridModelAimData.DirectionalSnapshot.z

		[instruction error - managed method being called is null]
		  = single15.

		Unity.Mathematics.float3 forward3 = .Forward
		System.Single single16 = forward3.z

		[instruction error - managed method being called is null]
		  = single16.

		System.Single single17 = UnityEngine.Mathf.Clamp01()

		INSN_1821FC0C8:
		System.Single blendTime2 = hybridModelAimData.BlendTime
		ulong local138 = 0

		Unity.Core.TimeData time3 = .Time
		hybridModelAimData.BlendTime = blendTime2

		INSN_1821FC0EC:

		Unity.Mathematics.float3 position = .Position
		System.Single single18 = position.z

		System.Boolean boolean8 = .HasComponent(local138) //(Entity entity)

		if (boolean8 == False)
            goto INSN_1821FC188
        endif

		ProjectM.Hybrid.HybridModelOffset item8 = .Item
		  = item8.
		single17 = local134

		INSN_1821FC188:

		[instruction error - managed method being called is null]
		  = item8.

		Unity.Mathematics.float3 up = .Up
		System.Single single19 = up.z

		[instruction error - managed method being called is null]
		  = single19.

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		transform.SetPositionAndRotation()

		Unity.Mathematics.float3 forward4 = .Forward
		System.Single single20 = forward4.z
		hybridModelAimData.LastDirection.z = single20
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> mountedEntities = displayClass.mountedEntities
		this.mountedEntities = mountedEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires
	System.Void WriteToDisplayClass(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> mountedEntities = this.mountedEntities
		displayClass.mountedEntities = mountedEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    UnityEngine.Transform transform = .For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModelAnimData hybridModelAnimData = .For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModel hybridModel = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem componentSystem, ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetAndSetHybridModelTransformSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_LocalToWorld_0 = constant20
		this._ComponentDataFromEntity_LocalToWorld_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_TargetDirection_1 = constant24
		this._ComponentDataFromEntity_TargetDirection_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.LocalControlled> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.LocalControlled>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LocalControlled_2 = constant28
		this._ComponentDataFromEntity_LocalControlled_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_EntityInput_3 = constant32
		this._ComponentDataFromEntity_EntityInput_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Shared> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Network.NetworkInterpolated_Shared>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_NetworkInterpolated_Shared_4 = constant36
		this._ComponentDataFromEntity_NetworkInterpolated_Shared_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Mounter_5 = constant40
		this._ComponentDataFromEntity_Mounter_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_6 = constant44
		this._ComponentDataFromEntity_AbilityBar_Shared_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_7 = constant48
		this._ComponentDataFromEntity_PrefabGUID_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelOffset> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelOffset>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_HybridModelOffset_8 = constant49
		this._ComponentDataFromEntity_HybridModelOffset_8.m_Cache = m_Cache9
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires <>c__DisplayClass_Vampires = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires>()
		return


