Type: ApplyAmplifyJob


	Generated Pseudocode:

	Declaring Type: ProjectM.AmplifyBuffSystem/ApplyAmplifyJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		if ( > local1)
		    ulong local3 = 0
		    ulong local4 = 0
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.AmplifyBuff> amplifyBuffType = this.AmplifyBuffType

		    Unity.Collections.NativeArray`1<ProjectM.AmplifyBuff> nativeArray = local3.GetNativeArray<ProjectM.AmplifyBuff>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Buff> buffType = this.BuffType

		    Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray2 = local3.GetNativeArray<ProjectM.Buff>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (nativeArray2 > 0)
		        ulong local11 = 0

		        if ( > local11)
		            ulong local12 = 0
		            Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> healthChangeEventType = this.HealthChangeEventType

		            Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> nativeArray3 = local10.GetNativeArray<ProjectM.StatChangeEvent>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		            if (nativeArray3 > 0)
		                System.Void* local17 = nativeArray3.m_Buffer
		                  = .

		                System.Boolean boolean = .HasFlag()

		                if (boolean == False)

		                    if ( == 0)

		                        [instruction error - managed method being called is null]

		                        if (boolean == False)

		                            if (constant28 <= local4)
		                                local16. = local20
		                                local16. = local1
		                            endif
                                    

		                            if (constant28 == local4)
		                            endif
                                    
		                            local11 += 1
		                            local12 += 32
		                        endif
                                
		                        local8. = constant18

		                        if (local11 == )
		                        endif
                                
		                        local2 += 1
		                        local3 += 32
		                    endif
                            
		                    return


