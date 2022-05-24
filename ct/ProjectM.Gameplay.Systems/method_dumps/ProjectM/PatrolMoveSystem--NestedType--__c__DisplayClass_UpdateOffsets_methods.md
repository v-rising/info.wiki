Type: <>c__DisplayClass_UpdateOffsets


	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.MovePatrolState& patrolState, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer>& offsets)
		ulong local6 = 0
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()
		ulong local8 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    if (get_Value != 0)
		        System.Boolean flip = patrolState.Flip

		        if (flip == False)
		              = .
		              = .

		            if (item == 0xFFFFFFFFFFFFFFFF)

		                [instruction error - managed method being called is null]
		                  = .
		                  = translation.
		            else
		                  = .
		                item += item
		                  = .
		                item += item
		                  = .
		                item += item

		                T value = item.Value

		                [instruction error - managed method being called is null]
		                  = .
		                  = .
		            else

		                [instruction error - managed method being called is null]
		                  = .
		                  = translation.
		            endif
                    

		            if (flip != False)
                        goto INSN_181BC297B
                    endif
		        endif
                

		        System.Single single = quaternionextensions.Angle()

		        Unity.Mathematics.quaternion quaternion = quaternionextensions.RotateTowards()

		        T value2 = .Value
		        System.Single speed = patrolState.Speed
		          = .

		        Unity.Mathematics.float3 float3 = ProjectM.PatrolMoveSystem._MoveTowards()
		        System.Single single2 = float3.z

		        single2..ctor()

		        INSN_181BC297B:

		        single2..ctor()

		        single2.set_Item()
		    endif
            
		    local8 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets
	System.Void ReadFromDisplayClass(ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.FormationOffsetBuffer> runtime_offsets = runtimes.runtime_offsets
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.MovePatrolState movePatrolState = .For(local6) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local6) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PatrolMoveSystem/ProjectM.<>c__DisplayClass_UpdateOffsets
	System.Void ScheduleTimeInitialize(ProjectM.PatrolMoveSystem componentSystem, ProjectM.PatrolMoveSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PatrolMoveSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return


