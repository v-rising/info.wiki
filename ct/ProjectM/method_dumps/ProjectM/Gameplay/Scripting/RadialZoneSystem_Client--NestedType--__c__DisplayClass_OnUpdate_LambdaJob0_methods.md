Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.CanFly& canFly)
		ulong local4 = 0
		this.localCharacter = entity

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		if (boolean == False)
		    ulong local7 = 0

		    if ( > local7)
		        ulong local9 = 0
		        ulong local10 = 0

		        Unity.Mathematics.float3 position = .Position
		        System.Single single = position.z

		        Unity.Entities.DynamicBuffer`1<T> item = .Item
		        ulong local17 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item2 = .Item
		              = translation.
		              = translation.

		            if (constant25 < )
		                local17 += 1

		                System.Int32 length2 = .Length
		            else
		                ulong local26 = 0

		                System.Int32 length3 = .Length

		                if (length3 > 0)

		                    ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData item3 = .Item
		                    ProjectM.SequenceGUID local30 = item3.Guid

		                    [instruction error - managed method being called is null]

		                    if (item3 != 0)
                                goto INSN_181A34C42
                            endif
		                    local26 += 1

		                    System.Int32 length4 = .Length
		                endif
                        

		                .Add()
		            endif
                    
		            local7 += 1
		             += 8
		            local10 += 64
		            local9 += 16
		        endif
                
		    endif
            
		    return

		    INSN_181A34C42:

		    ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData item4 = .Item

		    System.Single single2 = Unity.Mathematics.math.max()

		    .set_Item()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> radialZonePositions = displayClass.radialZonePositions
		this.localCharacter = constant1
		this.radialZonePositions = radialZonePositions
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> radialZones = displayClass.radialZones
		this.radialZones = radialZones
		Unity.Collections.NativeArray`1<ProjectM.Gameplay.Scripting.RadialZone_Sequence> radialZoneSequences = displayClass.radialZoneSequences
		this.radialZoneSequences = radialZoneSequences
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData> sequencesToPlay = displayClass.sequencesToPlay
		this.sequencesToPlay = sequencesToPlay
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> radialZonePositions = this.radialZonePositions
		displayClass.localCharacter = constant1
		displayClass.radialZonePositions = radialZonePositions
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> radialZones = this.radialZones
		displayClass.radialZones = radialZones
		Unity.Collections.NativeArray`1<ProjectM.Gameplay.Scripting.RadialZone_Sequence> radialZoneSequences = this.radialZoneSequences
		displayClass.radialZoneSequences = radialZoneSequences
		Unity.Collections.NativeList`1<ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/SequenceToPlayData> sequencesToPlay = this.sequencesToPlay
		displayClass.sequencesToPlay = sequencesToPlay
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.CanFly canFly = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Scripting.RadialZoneSystem_Client componentSystem, ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RadialZoneSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Gameplay.Scripting.RadialZone_Environment_HitSpheres> bufferFromEntity = .GetBufferFromEntity<ProjectM.Gameplay.Scripting.RadialZone_Environment_HitSpheres>()
		  = bufferFromEntity.
		this._BufferFromEntity_RadialZone_Environment_HitSpheres_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Scripting.RunWithoutJobSystem_00002D83$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Scripting.RadialZoneSystem_Client/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


