Type: <>c__DisplayClass_CheckTriggers


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers
	System.Void OriginalLambdaBody()
		System.Int32 100 = 100
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    T item = this.Item
		      = .
		      = .
		      = .
		      = .

		    .Clear()

		    if (item != 0)

		        if (item == 1)

		            .Clear()

		            System.Boolean boolean = ProjectM.Physics.Raycasting.SphereCast()

		            if (boolean != False)
		                ulong local11 = 0

		                System.Int32 length2 = .Length

		                if (length2 > 0)
		                    ulong local13 = 0

		                    T item2 = .Item
		                      = .

		                    .Add()
		                    local11 += 1

		                    System.Int32 length3 = .Length
		                else

		                    .Clear()

		                    System.Boolean boolean2 = .CalculateDistance()

		                    if (boolean2 != False)
		                        ulong local19 = 0

		                        System.Int32 length4 = .Length

		                        if (length4 > 0)
		                            ulong local21 = 0

		                            T item3 = .Item
		                              = .

		                            .Add()
		                            local19 += 1

		                            System.Int32 length5 = .Length
		                        endif
                                

		                        System.Int32 length6 = .Length

		                        T item4 = .Item

		                        System.Boolean boolean3 = ProjectM.Scripting.HitFilterUtility.Check()

		                        if (boolean3 != False)
                                    goto INSN_181F422EE
                                endif

		                        .RemoveAt(length6) //(Int32 index)

		                        INSN_181F422EE:

		                        System.Int32 length7 = .Length

		                        if (length7 <= 0)
                                    goto INSN_181F423A6
                                endif

		                        System.Int32 length8 = .Length

		                        System.Int32 length9 = .Length

		                        .Add()

		                        Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		                        .AddRange()

		                        INSN_181F423A6:
		                        local3 += 1

		                        System.Int32 length10 = .Length
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers
	System.Void ReadFromDisplayClass(ProjectM.Scripting.TriggerSystem/<>c__DisplayClass13_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData> local2 = displayClass.triggerData
		Unity.Physics.Broadphase local3 = displayClass.collisionWorld.Broadphase
		this.triggerData = local2
		Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult> local4 = displayClass.tempEntitiesHits
		this.tempEntitiesHits = local4
		Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> local5 = displayClass.tempDistanceHits
		this.tempDistanceHits = local5
		Unity.Physics.CollisionWorld local6 = displayClass.collisionWorld
		this.collisionWorld = local6
		  = displayClass.
		this.collisionWorld.Broadphase = local3
		  = displayClass.
		this. = local6
		  = displayClass.
		this. = local3
		  = displayClass.
		this. = local6
		  = displayClass.
		this. = local3
		this. = local6
		  = displayClass.



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers
	System.Void WriteToDisplayClass(ProjectM.Scripting.TriggerSystem/<>c__DisplayClass13_0& displayClass)
		Unity.Physics.Broadphase local2 = this.collisionWorld.Broadphase
		displayClass.triggerData = constant1
		Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult> local3 = this.tempEntitiesHits
		displayClass.tempEntitiesHits = local3
		Unity.Collections.NativeList`1<Unity.Physics.DistanceHit> local4 = this.tempDistanceHits
		displayClass.tempDistanceHits = local4
		Unity.Physics.CollisionWorld local5 = this.collisionWorld
		displayClass.collisionWorld = local5
		  = this.
		displayClass.collisionWorld.Broadphase = local2
		  = this.
		displayClass. = local5
		  = this.
		displayClass. = local2
		  = this.
		displayClass. = local5
		  = this.
		displayClass. = local2
		displayClass. = local5
		  = this.



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers
	System.Void ScheduleTimeInitialize(ProjectM.Scripting.TriggerSystem componentSystem, ProjectM.Scripting.TriggerSystem/<>c__DisplayClass13_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass13_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers/ProjectM.Scripting.RunWithoutJobSystem_00001396$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


