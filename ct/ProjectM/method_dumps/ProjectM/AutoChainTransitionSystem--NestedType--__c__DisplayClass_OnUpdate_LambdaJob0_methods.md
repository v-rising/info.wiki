Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AutoChainInstanceData& instance, ProjectM.SpawnChainData/SpawnChainConstants& chainConstants, ProjectM.SpawnChainData/SpawnChainInstance& chainInstance, ProjectM.SpawnChainData/ActiveChildElement& activeChildElement)
		ulong local6 = 0
		ulong local7 = 0

		if ( != 0xFFFFFFFFFFFFFFFF)

		    if ( != 0xFFFFFFFFFFFFFFFF)

		        ProjectM.SpawnChainBlobAsset value = .Value

		        ProjectM.SpawnChainBlobAsset/ChainElement item = value.Item

		        if (item.UseAutoTransition != local7)

		            if (item.UseAutoTransition == local7)
		            else

		                System.Int32 value2 = .Value

		                if (value2 < 10)

		                    if (value2 > 10)

		                        System.Boolean boolean = ProjectM.AutoChainTransitionSystem.TryProgressAutoChainTransitionTarget()

		                        if (boolean != False)

		                            ProjectM.SpawnChainBlobAsset value3 = .Value

		                            if (local7 < )

		                                ProjectM.SpawnChainBlobAsset value4 = .Value

		                                ProjectM.SpawnChainBlobAsset/ChainElement item2 = value4.Item

		                                if (item2.UseAutoTransition != False)
		                                endif
                                        

		                                if (this.spawnChainDebugEnabled == False)
                                            goto INSN_181B60DB8
                                        endif

		                                ProjectM.SpawnChainBlobAsset value5 = .Value

		                                ProjectM.SpawnChainBlobAsset/ChainElement item3 = value5.Item
		                                System.Object[] local30 = new System.Object[5]
		                                  = item.
		                                local30[0] = local30
		                                System.Int32 length = local30.Length
		                                local30[1] = local30
		                                local30[2] = local7
		                                local30[3] = local7
		                                local30[4] = local33

		                                System.String string = System.String.Format("AutoChain Progress, Original Step: {0}, MultiStep From {1} to element index {2} with Transition {3}. SurplusDuration: {4}", local30) //(String format, Object[] args)

		                                UnityEngine.Debug.Log(string) //(Object message)

		                                INSN_181B60DB8:

		                                Unity.Entities.Entity entity = .CreateEntity()

		                                System.Int32 value6 = .Value
		                                System.Int32 local41 = value6 + 1

		                                .Value = local41
		                            endif
                                    
		                        else
		                            instance.NextTransitionAttempt = 0xBFF0000000000000
		                        endif
                                
		                    endif
                            
		                    return
		                    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AutoChainTransitionSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeReference`1<System.Int32> eventsWrittenPerFrame = displayClass.eventsWrittenPerFrame
		this.serverElapsedSeconds = constant1
		System.Boolean spawnChainDebugEnabled = displayClass.spawnChainDebugEnabled
		this.eventsWrittenPerFrame = eventsWrittenPerFrame
		this.spawnChainDebugEnabled = spawnChainDebugEnabled
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.SpawnChainData/SpawnChainConstants> runtime_chainConstants = runtimes.runtime_chainConstants
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AutoChainInstanceData autoChainInstanceData = .For(local5) //(Int32 i)

		    ProjectM.SpawnChainData/SpawnChainConstants spawnChainConstants = .For(local5) //(Int32 i)

		    ProjectM.SpawnChainData/SpawnChainInstance spawnChainInstance = .For(local5) //(Int32 i)

		    ProjectM.SpawnChainData/ActiveChildElement activeChildElement = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AutoChainTransitionSystem componentSystem, ProjectM.AutoChainTransitionSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AutoChainTransitionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return


