Type: DisableEntitiesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DisableWhenNoPlayersInRangeSystem/DisableEntitiesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray = .GetNativeArray<Unity.Transforms.Translation>()

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .GetNativeArray()

		    Unity.Collections.NativeArray`1<ProjectM.CanPreventDisableWhenNoPlayersInRange> nativeArray3 = .GetNativeArray<ProjectM.CanPreventDisableWhenNoPlayersInRange>()

		    System.Boolean boolean2 = chunk.Has<ProjectM.CanPreventDisableWhenNoPlayersInRange>()
		    ulong local15 = 0

		    if ( > 0)

		        while (boolean2 != False)
		            ulong local16 = 0

		            System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()

		            if (boolean3 != False)
		                  = chunkIndex.
		                  = .

		                if (boolean3 == False)

		                    if (boolean3 == False)

		                        if (boolean3 == False)
                                    goto INSN_181C2AEBA
                                endif
		                    endif
                            
		                      = chunkIndex.

		                    System.Boolean isUserClose = .IsUserClose(local16) //(float3 worldPosition)

		                    if (isUserClose != False)
                                goto INSN_181C2AEBA
                            endif

		                    ProjectM.DisableWhenNoPlayersInRangeSystem.Disable()

		                    INSN_181C2AEBA:
		                    local15 += 1
		                    chunkIndex += 12
		                     += 8
		                endwhile
                        
		                goto INSN_181C2AE2E
                        
		            endif
                    
		        endif
                
		        return


