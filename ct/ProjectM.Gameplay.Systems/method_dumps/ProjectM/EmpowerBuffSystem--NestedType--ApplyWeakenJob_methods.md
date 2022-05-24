Type: ApplyWeakenJob


	Generated Pseudocode:

	Declaring Type: ProjectM.EmpowerBuffSystem/ApplyWeakenJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		if ( > local1)
		    ulong local3 = 0
		    ulong local4 = 0
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.EmpowerBuff> empowerBuffType = this.EmpowerBuffType

		    Unity.Collections.NativeArray`1<ProjectM.EmpowerBuff> nativeArray = local3.GetNativeArray<ProjectM.EmpowerBuff>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Buff> buffType = this.BuffType

		    Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray2 = local3.GetNativeArray<ProjectM.Buff>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (nativeArray2 > 0)
		        ulong local11 = 0

		        if ( > local11)
		            ulong local12 = 0
		            Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> healthChangeEventType = this.HealthChangeEventType

		            Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> nativeArray3 = local12.GetNativeArray<ProjectM.StatChangeEvent>()

		            if (nativeArray3 > 0)
		                System.Void* local17 = nativeArray3.m_Buffer
		                  = .

		                if (nativeArray3 == 0)
		                    ulong local18 = 0

		                    System.Boolean boolean = .HasComponent()

		                    if (boolean != False)

		                        ProjectM.EntityOwner item = .Item
		                    endif
                            

		                    [instruction error - managed method being called is null]

		                    if (boolean != False)
                                goto INSN_18197EE99
                            endif

		                    if (constant23 > local4)
                                goto INSN_18197EE99
                            endif
		                    local16. = constant25
		                    local16. = constant23
		                endif
                        

		                if (constant23 == local4)
		                endif
                        
		                local11 += 1
		                local12 += 32
		            endif
                    
		            local8. = constant20

		            if (local11 == )
		            endif
                    
		            local2 += 1
		            local3 += 32
		        endif
                
		        return


