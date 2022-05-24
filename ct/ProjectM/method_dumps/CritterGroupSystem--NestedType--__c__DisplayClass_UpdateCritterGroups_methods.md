Type: <>c__DisplayClass_UpdateCritterGroups


	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.CritterDataBuffer>& buffer, ProjectM.CritterGroup& critterGroup, Unity.Transforms.LocalToWorld& localToWorld)
		ulong local5 = 0
		  = local5.
		  = local5.
		  = local5.

		Unity.Mathematics.float3 position = .Position
		ProjectM.CritterSphere innerActiveSphere = critterGroup.InnerActiveSphere
		System.Single single = position.z

		if (innerActiveSphere != 0)

		    if (innerActiveSphere != 0)

		        if (innerActiveSphere == 0)
                    goto INSN_181B2A175
                endif

		        if (innerActiveSphere == 1)

		            if (critterGroup.State == innerActiveSphere)

		                System.Int32 length = buffer.Length

		                if (length > 0)
		                    ulong local11 = 0

		                    ProjectM.CritterDataBuffer item = buffer.Item

		                    ProjectM.CritterData componentData = buffer.GetComponentData<ProjectM.CritterData>()
		                    critterGroup.State = 2

		                    TValue item2 = buffer.Item
		                      = .
		                    ulong local23 = 0

		                    System.Int32 length2 = buffer.Length

		                    if (length2 > 0)

		                        ProjectM.CritterDataBuffer item3 = buffer.Item

		                        Unity.Transforms.LocalToWorld componentData2 = buffer.GetComponentData<Unity.Transforms.LocalToWorld>()
		                          = componentData2.
		                          = componentData2.
		                          = componentData2.

		                        Unity.Mathematics.float3 position2 = buffer.Position
		                        System.Single single2 = position2.z

		                        ProjectM.CritterData componentData3 = buffer.GetComponentData<ProjectM.CritterData>()
		                        ulong local32 = 0

		                        .SetComponentData<ProjectM.CritterData>()
		                        local23 += 1

		                        System.Int32 length3 = buffer.Length

		                        if (length3 > 0)

		                            ProjectM.CritterDataBuffer item4 = buffer.Item

		                            Unity.Transforms.LocalToWorld componentData4 = buffer.GetComponentData<Unity.Transforms.LocalToWorld>()
		                              = componentData4.
		                              = componentData4.
		                              = componentData4.

		                            Unity.Mathematics.float3 position3 = buffer.Position
		                            System.Single single3 = position3.z

		                            ProjectM.CritterData componentData5 = buffer.GetComponentData<ProjectM.CritterData>()
		                            ulong local49 = 0

		                            if (single2 > 1.1754943508222875E-38)
		                            else
		                            endif
                                    

		                            .SetComponentData<ProjectM.CritterData>()
		                            local23 += 1

		                            System.Int32 length4 = buffer.Length
		                        endif
                                

		                        if (critterGroup.HasFleeSoundEvent == False)
                                    goto INSN_181B2A100
                                endif

		                        .Add()

		                        INSN_181B2A100:
		                    endif
                            
		                endif
                        
		                return

		                INSN_181B2A175:

		                if (critterGroup.State != 0)
                            goto INSN_181B2A108
                        endif
		                ulong local60 = 0
		                critterGroup.State = 1
		                this.random = constant91
		                critterGroup.NumCritters = constant91

		                if (constant91 <= 0)
                            goto INSN_181B2A428
                        endif
		                this.random = constant99
		                ulong local64 = 0

		                Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		                  =  * .
		                this.random = constant102

		                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.AxisAngle()

		                .Add()
		                local60 += 1

		                INSN_181B2A428:

		                .Add()
		            endif
                    

		            if (critterGroup.State != 3)
                        goto INSN_181B2A15F
                    endif
		            ulong local72 = 0
		            critterGroup.State = local72



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
	System.Void ReadFromDisplayClass(CritterGroupSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeList`1<CritterGroupSystem/CritterSpawnTransform> newSpawnTransforms = displayClass.newSpawnTransforms
		Unity.Mathematics.Random random = displayClass.random
		this.random = random
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.newSpawnTransforms = newSpawnTransforms
		this.entityManager = entityManager
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newSpawnedGrp = displayClass.newSpawnedGrp
		this.newSpawnedGrp = newSpawnedGrp
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> closestPlayerPosPerEntity = displayClass.closestPlayerPosPerEntity
		this.closestPlayerPosPerEntity = closestPlayerPosPerEntity
		Unity.Collections.NativeList`1<Unity.Entities.Entity> escapeSoundGrp = displayClass.escapeSoundGrp
		this.escapeSoundGrp = escapeSoundGrp
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
	System.Void WriteToDisplayClass(CritterGroupSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeList`1<CritterGroupSystem/CritterSpawnTransform> newSpawnTransforms = this.newSpawnTransforms
		displayClass.random = constant1
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.newSpawnTransforms = newSpawnTransforms
		displayClass.entityManager = entityManager
		Unity.Collections.NativeList`1<Unity.Entities.Entity> newSpawnedGrp = this.newSpawnedGrp
		displayClass.newSpawnedGrp = newSpawnedGrp
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3> closestPlayerPosPerEntity = this.closestPlayerPosPerEntity
		displayClass.closestPlayerPosPerEntity = closestPlayerPosPerEntity
		Unity.Collections.NativeList`1<Unity.Entities.Entity> escapeSoundGrp = this.escapeSoundGrp
		displayClass.escapeSoundGrp = escapeSoundGrp
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.CritterGroup> runtime_critterGroup = runtimes.runtime_critterGroup
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.CritterGroup critterGroup = .For(local6) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
	System.Void ScheduleTimeInitialize(CritterGroupSystem componentSystem, CritterGroupSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CritterGroupSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups/RunWithoutJobSystem_0000005C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups <>c__DisplayClass_UpdateCritterGroups = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<CritterGroupSystem/<>c__DisplayClass_UpdateCritterGroups>()
		return


