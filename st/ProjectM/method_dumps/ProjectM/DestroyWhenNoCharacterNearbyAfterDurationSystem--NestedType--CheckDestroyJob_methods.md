Type: CheckDestroyJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem/CheckDestroyJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration> destroyWhenNoCharacterNearbyAfterDurationType = this.DestroyWhenNoCharacterNearbyAfterDurationType

		    Unity.Collections.NativeArray`1<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration> nativeArray = .GetNativeArray<ProjectM.DestroyWhenNoCharacterNearbyAfterDuration>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.DisabledDueToNoPlayersInRange> disabledDueToNoPlayersInRangeType = this.DisabledDueToNoPlayersInRangeType

		    System.Boolean boolean2 = chunk.Has<ProjectM.DisabledDueToNoPlayersInRange>(disabledDueToNoPlayersInRangeType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (boolean2 == False)

		        if (constant14 <= 0)
                    goto INSN_18474D867
                endif
		        ulong local11 = 0

		        System.Boolean isNaN = System.Double.IsNaN(local11) //(Double d)

		        if (isNaN == False)

		            if (isNaN <= False)
                        goto INSN_18474D7A3
                    endif
		        endif
                

		        INSN_18474D7A3:
		        local8. = local12

		        if (isNaN == False)
		        endwhile
                
		        goto INSN_18474D768
                
		        return
		    endif
            

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .GetNativeArray()

		    if (nativeArray2 <= 0)
                goto INSN_18474D867
            endif
		    ulong local20 = 0
		    System.Void* local21 = nativeArray2.m_Buffer
		    Unity.Entities.EntityCommandBuffer commandBuffer = this.CommandBuffer

		    ProjectM.Shared.DestroyUtility.DestroyWithReason()

		    if (nativeArray2 != 0)
                goto INSN_18474D820
            endif
		endif
        
		return


