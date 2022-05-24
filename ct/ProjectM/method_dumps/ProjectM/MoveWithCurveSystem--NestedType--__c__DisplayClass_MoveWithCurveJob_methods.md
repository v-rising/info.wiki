Type: <>c__DisplayClass_MoveWithCurveJob


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem/ProjectM.<>c__DisplayClass_MoveWithCurveJob
	System.Void OriginalLambdaBody()
		System.Int32 120 = 120
		ulong local2 = 0

		this.Clear()
		ulong local3 = 0

		System.Int32 length = .Length

		if (length > 0)
		    ulong local5 = 0

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        Unity.Assertions.Assert.IsTrue()

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            T item2 = .Item
		            local3 += 1

		            System.Int32 length3 = .Length
		        endif
                

		        if (local5 >= )
                    goto INSN_18203088D
                endif
		        ulong local12 = 0

		        [instruction error - managed method being called is null]

		        if (length2 == 0)
                    goto INSN_18203034D
                endif
		        ProjectM.CurveCollection curveDataMap = this.curveDataMap

		        System.Single single = .Evaluate(local12, curveDataMap) //(Single t, CurveCollection curveCollection)

		        if (local3 != -1)

		            T item3 = .Item

		            INSN_18203034D:
		            ulong local17 = 0

		            [instruction error - managed method being called is null]

		            if (item3 == 0)
                        goto INSN_182030382
                    endif
		            ProjectM.CurveCollection curveDataMap2 = this.curveDataMap

		            System.Single single2 = .Evaluate(local17, curveDataMap2) //(Single t, CurveCollection curveCollection)

		            INSN_182030382:
		            ulong local21 = 0

		            [instruction error - managed method being called is null]

		            if (item3 == 0)
                        goto INSN_1820303B7
                    endif
		            ProjectM.CurveCollection curveDataMap3 = this.curveDataMap

		            System.Single single3 = .Evaluate(local21, curveDataMap3) //(Single t, CurveCollection curveCollection)

		            INSN_1820303B7:

		            [instruction error - managed method being called is null]
		              = .
		              = .

		            ProjectM.DebugHelper.LogIfNaN()
		            ulong local27 = 0

		            if (constant58 > 0x7F800000)
                        goto INSN_18203088D
                    endif

		            if (local28 != 0)
                        goto INSN_18203088D
                    endif

		            if (4 > 0x7F800000)
                        goto INSN_18203088D
                    endif

		            T item4 = .Item
		              = .

		            ProjectM.DebugHelper.LogIfNaN()

		            ProjectM.DebugHelper.LogIfNaN()

		            System.Boolean boolean2 = .HasComponent()

		            if (boolean2 == False)
                        goto INSN_182030697
                    endif

		            ProjectM.LastTranslation item5 = .Item

		            .set_Item()

		            INSN_182030697:

		            .set_Item()

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 == False)
                        goto INSN_18203085A
                    endif

		            if (boolean3 == True)
                        goto INSN_1820307FB
                    endif

		            if (boolean3 != True)
                        goto INSN_18203085A
                    endif

		            System.Boolean boolean4 = .HasComponent()

		            if (boolean4 == False)
                        goto INSN_18203085A
                    endif

		            ProjectM.TargetDirection item6 = .Item

		            [instruction error - managed method being called is null]

		            System.Boolean boolean5 = .HasComponent()

		            INSN_1820307FB:

		            System.Boolean boolean6 = .HasComponent()

		            if (boolean6 == False)
                        goto INSN_18203085A
                    endif

		            ProjectM.TargetDirection item7 = .Item

		            .set_Item()

		            INSN_18203085A:

		            this.Add()
		        endif
                
		        local3 += 1

		        System.Int32 length4 = .Length
		    endif
            

		    .Clear()

		    System.Int32 length5 = this.Length

		    if (length5 <= 0)
                goto INSN_182030968
            endif

		    T item8 = this.Item

		    .Add()
		    local3 += 1

		    System.Int32 length6 = this.Length

		    INSN_182030968:

		    .Clear()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem/ProjectM.<>c__DisplayClass_MoveWithCurveJob
	System.Void ReadFromDisplayClass(ProjectM.MoveWithCurveSystem/<>c__DisplayClass10_0& displayClass)
		System.Double currentTime = displayClass.currentTime
		Unity.Entities.LookupCache m_Cache = displayClass.getTranslation.m_Cache
		this.currentTime = currentTime
		System.Boolean isServer = displayClass.isServer
		this.thisFrameState = constant1
		this.isServer = isServer
		Unity.Collections.NativeList`1<ProjectM.MovementCurveEntry> movementCurves = displayClass.movementCurves
		this.movementCurves = movementCurves
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		this.getTranslation = getTranslation
		Unity.Collections.NativeList`1<ProjectM.MoveWithCurveSystem/CurveState> lastFrameState = displayClass.lastFrameState
		this.getTranslation.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getLastTranslation.m_Cache
		this.lastFrameState = lastFrameState
		ProjectM.CurveCollection curveDataMap = displayClass.curveDataMap
		this.curveDataMap = curveDataMap
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> getLastTranslation = displayClass.getLastTranslation
		this.getLastTranslation = getLastTranslation
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> getRotation = displayClass.getRotation
		this.getLastTranslation.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getRotation.m_Cache
		this.getRotation = getRotation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> getTargetDirection = displayClass.getTargetDirection
		this.getRotation.m_Cache = m_Cache3
		Unity.Entities.LookupCache m_Cache4 = displayClass.getTargetDirection.m_Cache
		this.getTargetDirection = getTargetDirection
		this.getTargetDirection.m_Cache = m_Cache4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem/ProjectM.<>c__DisplayClass_MoveWithCurveJob
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveWithCurveSystem/ProjectM.<>c__DisplayClass_MoveWithCurveJob
	System.Void ScheduleTimeInitialize(ProjectM.MoveWithCurveSystem componentSystem, ProjectM.MoveWithCurveSystem/<>c__DisplayClass10_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return


