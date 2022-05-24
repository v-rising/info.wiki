Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.UI.BuildMenuWallpaperOperation& operation, ProjectM.UI.BuildMenuWallpaperOperationSequenceData& sequenceData)
		System.Int32 80 = 80
		System.Int32 100 = 100
		ulong local9 = 0

		Unity.Entities.Entity item = this.Item
		ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		ProjectM.BlueprintData componentData = <>4__this.GetComponentData<ProjectM.BlueprintData>()
		operation.Issues = local9
		  = translation.

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile(<>4__this) //(float2 pos)
		System.Int32 local21 = int2.x
		local21 -= item

		[instruction error - managed method being called is null]
		ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this2 = this.<>4__this
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = <>4__this2._TileModelSpatialLookupMap

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = local21.GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)

		Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager entityManager2 = <>4__this3.EntityManager
		System.Int32 128 = 128
		  = translation.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		ulong local45 = 0

		System.Boolean boolean = ProjectM.SnappingPointUtilities.TryFindSnappingPoint()
		ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this4 = this.<>4__this

		Unity.Entities.EntityManager entityManager3 = <>4__this4.EntityManager
		ulong local51 = 0

		ProjectM.UI.BuildMenuWallpaperOperationSystem.ResetOperationPreview(entityManager3, operation) //(EntityManager entityManager, BuildMenuWallpaperOperation& operation)
		ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this5 = this.<>4__this

		if (boolean != False)
		    ulong local53 = 0

		    Unity.Entities.EntityManager entityManager4 = <>4__this5.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.WallpaperStyles>(entityManager4, local53, local51) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)
		        ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this6 = this.<>4__this
		        ulong local57 = 0

		        Unity.Entities.EntityManager entityManager5 = <>4__this6.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager5, local57, local51) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean3 != False)

		            if (operation.Active != local9)
		                ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this7 = this.<>4__this
		                ulong local61 = 0

		                Unity.Entities.EntityManager entityManager6 = <>4__this7.EntityManager

		                ProjectM.WallpaperForceDamaged componentData2 = .GetComponentData<ProjectM.WallpaperForceDamaged>(local61) //(Entity entity)

		                if (componentData2 == 0)
		                    ulong local64 = 0
		                    ulong local65 = 0

		                    ProjectM.WallpaperStyleBlob value = .Value

		                    if ( > local64)

		                        ProjectM.WallpaperStyleBlob value2 = .Value

		                        ProjectM.WallpaperStyleData item2 = value2.Item

		                        [instruction error - managed method being called is null]
		                        local65 += 1

		                        ProjectM.WallpaperStyleBlob value3 = .Value

		                        ProjectM.WallpaperStyleBlob value4 = .Value

		                        ProjectM.WallpaperStyleData item3 = value4.Item
		                    endif
                            

		                    if (boolean == True)
                                goto INSN_181A063DE
                            endif
		                    ulong local73 = 0

		                    ProjectM.WallpaperOrientation orientationForRotation = ProjectM.WallpaperUtility.GetOrientationForRotation()
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this8 = this.<>4__this
		                    ulong local76 = 0

		                    Unity.Entities.EntityManager entityManager7 = <>4__this8.EntityManager

		                    System.Byte currentMeshVariationIndex = ProjectM.WallpaperUtility.GetCurrentMeshVariationIndex(entityManager7, local76, local73, orientationForRotation) //(EntityManager entityManager, Entity entity, ObjectSplits splitsPerStyle, WallpaperOrientation targetOrientation)
		                    Unity.Entities.Entity localPlayer = this.localPlayer

		                    System.Boolean isAllies = .IsAllies(local76, localPlayer) //(Entity selfEntity, Entity targetEntity)
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this9 = this.<>4__this
		                    System.Boolean local83 = isAllies == False
		                    Unity.Entities.Entity localPlayer2 = this.localPlayer

		                    System.Boolean boolean4 = <>4__this9.CanAfford(local64, localPlayer2) //(PrefabGUID styleBlueprintGUID, Entity localPlayer)

		                    if (boolean4 != False)
                                goto INSN_181A05892
                            endif

		                    INSN_181A05892:
		                    ProjectM.UI.BuildMenuWallpaperOperationIssues issues = operation.Issues
		                    System.Int32 local88 = issues.value__
		                    System.Boolean local89 = boolean == currentMeshVariationIndex

		                    if (local89 == False)
                                goto INSN_181A058B3
                            endif
		                    operation.Issues = local88

		                    INSN_181A058B3:

		                    if ( == local9)
                                goto INSN_181A058C9
                            endif
		                    operation.Issues = local88

		                    INSN_181A058C9:
		                    System.Boolean local90 = local88 == 0

		                    if (local89 == True)
                                goto INSN_181A05A0F
                            endif

		                    if (local89 == True)
                                goto INSN_181A05983
                            endif

		                    if (local89 != True)
                                goto INSN_181A05A8B
                            endif
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this10 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager8 = <>4__this10.EntityManager

		                    ProjectM.Wallpaper_FourSplits componentData3 = <>4__this10.GetComponentData<ProjectM.Wallpaper_FourSplits>()
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this11 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager9 = <>4__this11.EntityManager

		                    .SetComponentData<ProjectM.Wallpaper_FourSplits>()

		                    INSN_181A05983:
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this12 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager10 = <>4__this12.EntityManager

		                    ProjectM.Wallpaper_TwoSplits componentData4 = <>4__this12.GetComponentData<ProjectM.Wallpaper_TwoSplits>()
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this13 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager11 = <>4__this13.EntityManager

		                    .SetComponentData<ProjectM.Wallpaper_TwoSplits>()

		                    INSN_181A05A0F:
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this14 = this.<>4__this
		                    ulong local108 = 0

		                    Unity.Entities.EntityManager entityManager12 = <>4__this14.EntityManager

		                    ProjectM.Wallpaper_NotSplit componentData5 = .GetComponentData<ProjectM.Wallpaper_NotSplit>(local108) //(Entity entity)
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this15 = this.<>4__this
		                    ulong local112 = 0

		                    Unity.Entities.EntityManager entityManager13 = <>4__this15.EntityManager

		                    .SetComponentData<ProjectM.Wallpaper_NotSplit>(local112, componentData5) //(Entity entity, T componentData)

		                    INSN_181A05A8B:
		                    operation.OverriddenOrientation = orientationForRotation
		                    operation.CurrentPreviewedEntity = entityManager13

		                    System.Int32 orientationIndex = ProjectM.WallpaperUtility.GetOrientationIndex()
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this16 = this.<>4__this
		                    boolean += orientationIndex

		                    System.Boolean boolean5 = <>4__this16.ShouldUpdateSequences()

		                    if (boolean5 == False)
                                goto INSN_181A05F7C
                            endif
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this17 = this.<>4__this

		                    <>4__this17.DestroyActiveSequences(entity) //(Entity operationEntity)
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this18 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager14 = <>4__this18.EntityManager
		                    Unity.Entities.Entity currentPreviewedEntity = operation.CurrentPreviewedEntity
		                    ulong local125 = 0

		                    System.Boolean boolean6 = .Exists(currentPreviewedEntity) //(Entity entity)

		                    if (boolean6 == False)
                                goto INSN_181A05F5F
                            endif

		                    if (local88 != 0)
                                goto INSN_181A05B38
                            endif

		                    INSN_181A05B38:

		                    [instruction error - managed method being called is null]

		                    System.Boolean boolean7 = this.TryGetValue(boolean6, local125) //(TKey key, TValue& item)

		                    if (boolean7 == False)
                                goto INSN_181A05F5F
                            endif
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this19 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager15 = <>4__this19.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer = <>4__this19.GetBuffer<ProjectM.WallpaperInstanceBuffer>()

		                    System.Int32 length = <>4__this19.Length

		                    if (length <= 0)
                                goto INSN_181A05F5F
                            endif

		                    T item4 = <>4__this19.Item

		                    if (constant122 != boolean)
                                goto INSN_181A05F3E
                            endif
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this20 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager16 = <>4__this20.EntityManager

		                    System.Boolean boolean8 = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		                    if (boolean8 == False)
                                goto INSN_181A05F3E
                            endif
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this21 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager17 = <>4__this21.EntityManager

		                    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = <>4__this21.GetBuffer<Unity.Entities.LinkedEntityGroup>()

		                    System.Int32 length2 = <>4__this21.Length

		                    if (length2 <= 0)
                                goto INSN_181A05EFF
                            endif

		                    Unity.Entities.LinkedEntityGroup item5 = <>4__this21.Item
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this22 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager18 = <>4__this22.EntityManager

		                    Unity.Transforms.LocalToWorld componentData6 = <>4__this22.GetComponentData<Unity.Transforms.LocalToWorld>()
		                    ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this23 = this.<>4__this
		                      = componentData6.
		                      = componentData6.
		                      = componentData6.

		                    Unity.Entities.EntityManager entityManager19 = <>4__this23.EntityManager

		                    Unity.Mathematics.float3 position = <>4__this23.Position
		                    System.Single single = position.z

		                    Unity.Mathematics.quaternion rotation = <>4__this23.Rotation

		                    ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		                    ulong local160 = 0
		                      = single.

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (sequenceState == 0)
                                goto INSN_181A05DD0
                            endif

		                    UnityEngine.Debug.LogError("Trying to create a Build Wallpaper Sequence but LocalPlayer to be set in CharacterEntity slot does not exist!") //(Object message)

		                    INSN_181A05DD0:
		                      = single.

		                    Unity.Entities.EntityManager entityManager20 = .EntityManager

		                    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit("Trying to create a Build Wallpaper Sequence but LocalPlayer to be set in CharacterEntity slot does not exist!") //(String b)
		                      = single.
		                      = fixedString64.

		                    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()
		                      = single.

		                    Unity.Entities.EntityManager entityManager21 = sequenceState.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement> buffer3 = sequenceState.GetBuffer<ProjectM.UI.BuildMenuWallpaperOperationActiveSequenceElement>()

		                    System.Int32 int32 = sequenceState.Add(sequenceState) //(T elem)
		                      = single.

		                    Unity.Entities.EntityManager entityManager22 = sequenceState.EntityManager

		                    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer4 = sequenceState.GetBuffer<Unity.Entities.LinkedEntityGroup>()
		                    local9 += 1

		                    System.Int32 length3 = sequenceState.Length

		                    INSN_181A05EFF:
		                      = single.

		                    Unity.Entities.EntityManager entityManager23 = sequenceState.EntityManager
		                      = item5.

		                    Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer5 = sequenceState.GetBuffer<ProjectM.WallpaperInstanceBuffer>()

		                    INSN_181A05F3E:
		                    sequenceState += 1

		                    System.Int32 length4 = sequenceState.Length

		                    INSN_181A05F5F:
		                      = item5.
		                    sequenceState.Id = length4
		                      = item5.
		                    sequenceState. = length4
		                    sequenceState. = 0

		                    INSN_181A05F7C:
		                      = single.

		                    System.Boolean isInputDown = sequenceState.IsInputDown()

		                    if (isInputDown == False)
                                goto INSN_181A063BC
                            endif

		                    if (local88 != 0)
                                goto INSN_181A063BC
                            endif
		                      = single.
		                    ulong local185 = 0

		                    Unity.Entities.EntityManager entityManager24 = sequenceState.EntityManager

		                    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.BuildWallpaperEvent>(entityManager24, local185) //(EntityManager entityManager, T eventData)
		                      = single.
		                    ulong local188 = 0

		                    Unity.Entities.EntityManager entityManager25 = entityManager24.EntityManager
		                      = item5.
		                    ulong local190 = 0

		                    System.Boolean boolean9 = .Exists(local188) //(Entity entity)

		                    if (boolean9 == False)
                                goto INSN_181A063BC
                            endif

		                    [instruction error - managed method being called is null]

		                    System.Boolean boolean10 = single.TryGetValue(boolean9, local190) //(TKey key, TValue& item)

		                    if (boolean10 == False)
                                goto INSN_181A063BC
                            endif
		                      = single.

		                    Unity.Entities.EntityManager entityManager26 = single.EntityManager
		                      = item5.

		                    Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer6 = single.GetBuffer<ProjectM.WallpaperInstanceBuffer>()

		                    System.Int32 length5 = single.Length

		                    if (length5 <= 0)
                                goto INSN_181A063BC
                            endif

		                    T item6 = single.Item

		                    if (constant185 != local9)
                                goto INSN_181A0639E
                            endif
		                      = single.

		                    Unity.Entities.EntityManager entityManager27 = single.EntityManager

		                    System.Boolean boolean11 = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		                    if (boolean11 == False)
                                goto INSN_181A0639E
                            endif
		                      = single.

		                    Unity.Entities.EntityManager entityManager28 = .EntityManager

		                    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer7 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		                    System.Int32 length6 = .Length

		                    if (length6 <= 0)
                                goto INSN_181A0635F
                            endif

		                    Unity.Entities.LinkedEntityGroup item7 = .Item
		                      = single.

		                    Unity.Entities.EntityManager entityManager29 = .EntityManager

		                    Unity.Transforms.LocalToWorld componentData7 = .GetComponentData<Unity.Transforms.LocalToWorld>()
		                      = single.
		                      = componentData7.
		                      = componentData7.
		                      = componentData7.

		                    Unity.Entities.EntityManager entityManager30 = .EntityManager

		                    Unity.Mathematics.float3 position2 = .Position

		                    Unity.Mathematics.quaternion rotation2 = .Rotation

		                    ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		                      = single.

		                    Unity.Entities.EntityManager entityManager31 = entityManager30.EntityManager

		                    Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		                      = fixedString642.

		                    ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Boolean>()
		                      = single.

		                    Unity.Entities.EntityManager entityManager32 = sequenceState2.EntityManager

		                    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer8 = sequenceState2.GetBuffer<Unity.Entities.LinkedEntityGroup>()
		                    entityManager31 += 1

		                    System.Int32 length7 = sequenceState2.Length

		                    INSN_181A0635F:
		                      = single.

		                    Unity.Entities.EntityManager entityManager33 = sequenceState2.EntityManager
		                      = item7.

		                    Unity.Entities.DynamicBuffer`1<ProjectM.WallpaperInstanceBuffer> buffer9 = sequenceState2.GetBuffer<ProjectM.WallpaperInstanceBuffer>()

		                    INSN_181A0639E:
		                    local9 += 1

		                    System.Int32 length8 = sequenceState2.Length

		                    INSN_181A063BC:
		                    return
		                endif
                        
		            endif
                    

		            <>4__this5.ResetSequences(entity, local51) //(Entity operationEntity, BuildMenuWallpaperOperationSequenceData& sequenceData)
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.BuildMenuWallpaperOperationSystem/<>c__DisplayClass12_0& displayClass)
		this.prefabLookupMap = constant1
		ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.collisionWorld = collisionWorld
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.collisionWorld.Broadphase = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		<>4__this. = collisionWorld
		<>4__this. = broadphase
		<>4__this.m_StatePtr = collisionWorld
		<>4__this._PrefabCollectionSystem = broadphase
		<>4__this._InputSystem = collisionWorld
		<>4__this._OperationQuery = broadphase
		<>4__this._InputState = collisionWorld
		<>4__this._InputState.InputsDown = broadphase
		ProjectM.Shared.Mathematics.Ray mouseRay = displayClass.mouseRay
		this.mouseRay = mouseRay
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.BuildMenuWallpaperOperationSystem/<>c__DisplayClass12_0& displayClass)
		displayClass.prefabLookupMap = constant1
		ProjectM.UI.BuildMenuWallpaperOperationSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.collisionWorld = collisionWorld
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.collisionWorld.Broadphase = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		<>4__this. = collisionWorld
		<>4__this. = broadphase
		<>4__this.m_StatePtr = collisionWorld
		<>4__this._PrefabCollectionSystem = broadphase
		<>4__this._InputSystem = collisionWorld
		<>4__this._OperationQuery = broadphase
		<>4__this._InputState = collisionWorld
		<>4__this._InputState.InputsDown = broadphase
		ProjectM.Shared.Mathematics.Ray mouseRay = this.mouseRay
		displayClass.mouseRay = mouseRay
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.teamChecker = teamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		Unity.Entities.Entity localPlayer = this.localPlayer
		displayClass.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		T t3 = .For()
		  = .

		ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()

		.WriteBack()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 120 = 120
		ulong local4 = 0

		ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_translation._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_operation._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuWallpaperOperationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.BuildMenuWallpaperOperationSystem componentSystem, ProjectM.UI.BuildMenuWallpaperOperationSystem/<>c__DisplayClass12_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)
		return


