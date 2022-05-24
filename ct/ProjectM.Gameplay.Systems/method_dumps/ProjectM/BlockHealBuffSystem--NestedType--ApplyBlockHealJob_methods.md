Type: ApplyBlockHealJob


	Generated Pseudocode:

	Declaring Type: ProjectM.BlockHealBuffSystem/ApplyBlockHealJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		if ( > local1)
		    ulong local3 = 0
		    ulong local4 = 0
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.BlockHealBuff> blockHealBuffType = this.BlockHealBuffType

		    Unity.Collections.NativeArray`1<ProjectM.BlockHealBuff> nativeArray = local3.GetNativeArray<ProjectM.BlockHealBuff>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Buff> buffType = this.BuffType

		    Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray2 = local3.GetNativeArray<ProjectM.Buff>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (nativeArray2 > 0)
		        ulong local11 = 0

		        if ( > local11)
		            ulong local12 = 0
		            Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> healthChangeEventType = this.HealthChangeEventType

		            Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> nativeArray3 = local8.GetNativeArray<ProjectM.StatChangeEvent>()

		            if (nativeArray3 > 0)
		                System.Void* local18 = nativeArray3.m_Buffer
		                  = .

		                if (nativeArray3 == 0)

		                    if (local4 <= "{il2cpp array field local17->}")

		                        [instruction error - managed method being called is null]

		                        if (nativeArray3 == 0)

		                            if (nativeArray3 == 0)
		                            else
		                            endif
                                    
		                            local17. = constant25
		                            local17. = constant23
		                        endif
                                

		                        if (nativeArray3 == 0)
		                        endif
                                
		                        local11 += 1
		                        local12 += 32
		                    endif
                            

		                    if (local11 == )
		                    endif
                            
		                    local2 += 1
		                    local3 += 32
		                endif
                        
		                return


