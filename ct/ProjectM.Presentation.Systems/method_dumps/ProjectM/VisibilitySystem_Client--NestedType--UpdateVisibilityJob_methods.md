Type: UpdateVisibilityJob


	Generated Pseudocode:

	Declaring Type: ProjectM.VisibilitySystem_Client/UpdateVisibilityJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Stealthable> stealthableType = this.StealthableType

		System.Boolean boolean = chunk.Has<ProjectM.Stealthable>(stealthableType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Stealthable> stealthableType2 = this.StealthableType

		Unity.Collections.NativeArray`1<ProjectM.Stealthable> nativeArray3 = chunk.GetNativeArray<ProjectM.Stealthable>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Hideable> hideableType = this.HideableType

		Unity.Collections.NativeArray`1<ProjectM.Hideable> nativeArray4 = chunk.GetNativeArray<ProjectM.Hideable>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.CanFly> canFlyType = this.CanFlyType

		System.Boolean boolean2 = chunk.Has<ProjectM.CanFly>(canFlyType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.VisibleFromFlight> visibleFromFlightType = this.VisibleFromFlightType

		System.Boolean boolean3 = chunk.Has<ProjectM.VisibleFromFlight>(visibleFromFlightType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.CanFly> canFlyType2 = this.CanFlyType

		Unity.Collections.NativeArray`1<ProjectM.CanFly> nativeArray5 = chunk.GetNativeArray<ProjectM.CanFly>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Dead> deadType = this.DeadType

		System.Boolean boolean4 = chunk.Has<ProjectM.Dead>(deadType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.LocalControlled> localControlledType = this.LocalControlledType

		System.Boolean boolean5 = chunk.Has<ProjectM.Network.LocalControlled>(localControlledType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Dead> deadType2 = this.DeadType

		Unity.Collections.NativeArray`1<ProjectM.Dead> nativeArray6 = chunk.GetNativeArray<ProjectM.Dead>()
		ulong local27 = 0

		if (chunk > 0)

		    ProjectM.Hideable elementAsRef = SLSNativeArrayExtensions.GetElementAsRef<ProjectM.Hideable>()

		    if ( != 0)

		        if ( > 0)
                    goto INSN_1821B6B0A
                endif
		    endif
            

		    if (this.LineOfSightEnabled != False)
                goto INSN_1821B6834
            endif

		    INSN_1821B6834:
		    Unity.Entities.Entity source = this.Source

		    [instruction error - managed method being called is null]

		    if (this.LineOfSightEnabled != False)
                goto INSN_1821B6B87
            endif

		    if (this.SourceFlying == boolean5)
                goto INSN_1821B6893
            endif

		    if (this.SourceFlyingVision == boolean5)
                goto INSN_1821B6893
            endif

		    if ( == boolean5)
                goto INSN_1821B6888
            endif

		    System.Boolean boolean6 = ProjectM.ModifiableBool.op_Implicit()

		    if (boolean6 != False)
                goto INSN_1821B6893
            endif

		    INSN_1821B6888:

		    if ( == 0)
                goto INSN_1821B6B05
            endif

		    INSN_1821B6893:

		    if (constant52 > 0x7F800000)
                goto INSN_1821B6B0F
            endif

		    if (local35 != 0)
                goto INSN_1821B6B0F
            endif

		    if (local36 > 0x7F800000)
                goto INSN_1821B6B0F
            endif

		    System.Boolean boolean7 = .Has<ProjectM.VisibleFromFlight>()

		    if (boolean7 != False)
                goto INSN_1821B69A1
            endif

		    if ( > this.VisionRangeSq)
                goto INSN_1821B6B05
            endif

		    INSN_1821B69A1:

		    System.Boolean isAllies = .IsAllies()

		    if (boolean == False)
                goto INSN_1821B6A3E
            endif

		    System.Boolean boolean8 = ProjectM.ModifiableBool.op_Implicit()

		    if (boolean8 == False)
                goto INSN_1821B69F6
            endif

		    System.Boolean boolean9 = ProjectM.ModifiableBool.op_Implicit()

		    if (boolean9 != False)
                goto INSN_1821B6B05
            endif

		    INSN_1821B69F6:

		    [instruction error - managed method being called is null]

		    if (boolean9 == True)
                goto INSN_1821B6A3E
            endif

		    if (this.SourceStealthBushId == -1)
                goto INSN_1821B6A3E
            endif

		    [instruction error - managed method being called is null]

		    if (boolean9 != this.SourceStealthBushId)
                goto INSN_1821B6B05
            endif

		    INSN_1821B6A3E:
		      = this.
		    System.Single single = this.SourcePosition.z
		      = this.

		    System.Boolean boolean10 = ProjectM.LineOfSightUtility.LineOfSight()

		    if (boolean10 != False)
                goto INSN_1821B6B8C
            endif

		    INSN_1821B6B05:

		    INSN_1821B6B0A:

		    INSN_1821B6B0F:

		    System.String string = System.String.Format("targetPosition is NaN for target entity: {0}:{1}", boolean10, boolean10) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_1821B6B87:

		    INSN_1821B6B8C:
		    local27 += 1
		     += 60
		     += 12
		     += 20
		endif
        
		return


