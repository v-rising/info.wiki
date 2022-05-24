Type: <>c__DisplayClass_UnreservedEnemyColorIndex


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex
	System.Void OriginalLambdaBody()
		  = this.
		ulong local1 = 0
		 += 72
		 += 1

		if ( != 0)
		    System.Single currentTime = this.currentTime

		    if (currentTime > )
		    endif
            

		    if ( == 0)
                goto INSN_1806668E2
            endif
		    System.Single currentTime2 = this.currentTime

		    if (currentTime2 <= )
                goto INSN_1806668E2
            endif

		    INSN_1806668E2:
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == 0)
                goto INSN_180666918
            endif
		    System.Single currentTime3 = this.currentTime

		    if (currentTime3 <= )
                goto INSN_180666918
            endif

		    INSN_180666918:
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == 0)
                goto INSN_180666950
            endif
		    System.Single currentTime4 = this.currentTime

		    if (currentTime4 <= )
                goto INSN_180666950
            endif

		    INSN_180666950:
		     += 144

		    if (currentTime4 == )

		        if (local1 < )
		            System.Int32 0 = 0
		             -= local1
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            if (0 != 0)
		                System.Single currentTime5 = this.currentTime

		                if (currentTime5 > )
		                endif
                        
		                 += 36

		                if (currentTime5 == )
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex
	System.Void ReadFromDisplayClass(ProjectM.UI.ReservedEnemyTeamSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeArray`1<ProjectM.UI.ReservedEnemyTeamSystem/ReservedEnemyColorIndex> reservedEnemyColorIndexArray = displayClass.reservedEnemyColorIndexArray
		System.Single currentTime = displayClass.currentTime
		this.currentTime = currentTime
		this.reservedEnemyColorIndexArray = reservedEnemyColorIndexArray
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex
	System.Void WriteToDisplayClass(ProjectM.UI.ReservedEnemyTeamSystem/<>c__DisplayClass5_0& displayClass)
		System.Single currentTime = this.currentTime
		displayClass.currentTime = currentTime
		displayClass.reservedEnemyColorIndexArray = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex
	System.Void Execute()

		this.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex
	System.Void ScheduleTimeInitialize(ProjectM.UI.ReservedEnemyTeamSystem componentSystem, ProjectM.UI.ReservedEnemyTeamSystem/<>c__DisplayClass5_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex/ProjectM.UI.RunWithoutJobSystem_000003D6$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReservedEnemyTeamSystem/ProjectM.UI.<>c__DisplayClass_UnreservedEnemyColorIndex
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


