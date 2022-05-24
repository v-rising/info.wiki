Type: <>c__DisplayClass_UpdatePlayerInputs


	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CameraUser& cameraUser, Unity.Transforms.Translation& translation, ProjectM.Controller& controller)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
		    System.Int32 2 = 2

		    System.Single analogValue = this.GetAnalogValue(2) //(AnalogInput inputType)
		    ulong local9 = 0
		    ulong local10 = 0

		    System.Boolean boolean2 = ProjectM.FloatExtensions.ApproxEquals(analogValue, local9) //(Single a, Single b)
		    System.Int32 2 = 2

		    System.Single analogValue2 = .GetAnalogValue(2) //(AnalogInput inputType)
		    ulong local15 = 0

		    System.Boolean boolean3 = ProjectM.FloatExtensions.ApproxEquals(analogValue2, local15) //(Single a, Single b)
		    System.Int64 local17 = 0x3C0000000007FFF4

		    if ( == local17)
		        System.Boolean local19 = boolean3 == False
		        System.Boolean local21 = boolean2 != False

		        if (boolean2 == False)

		            System.Boolean isInputDown = .IsInputDown()

		            if (isInputDown == False)
                        goto INSN_181971C29
                    endif
		            System.Boolean local25 = this.isAutoMoving == False
		            this.isAutoMoving = local25
		        else
		            this.isAutoMoving = False
		        endif
                

		        if (this.isAutoMoving == False)
                    goto INSN_181971C67
                endif
		        System.Int32 2 = 2

		        .SetAnalogValue(2, 1) //(AnalogInput inputType, Single value)

		        INSN_181971C67:
		        System.Int32 1 = 1

		        System.Single analogValue3 = .GetAnalogValue(1) //(AnalogInput inputType)
		        System.Int32 2 = 2

		        System.Single analogValue4 = .GetAnalogValue(2) //(AnalogInput inputType)

		        T item = .Item
		          = .
		          = .
		        this.inputState = constant34
		          = .
		        this.inputState = 1
		        this.inputState = analogValue4
		          = .
		        this.inputState = constant34
		          = .
		        this.inputState = analogValue4
		          = .
		        this.inputState = constant34
		          = .
		        this.inputState = analogValue4
		          = .
		        this.inputState = analogValue4
		          = .
		        this.inputState = constant34
		          = .
		          = .
		        this.inputState = analogValue4
		        this.inputState = constant34
		        this.inputState = item

		        [instruction error - managed method being called is null]
		          = .

		        if (this.resetMovementCameraDirection == False)
                    goto INSN_181971EAB
                endif

		        INSN_181971EAB:

		        Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		        System.Single single = float3.z

		        [instruction error - managed method being called is null]
		          = single.

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		        [instruction error - managed method being called is null]
		          = analogValue4.

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single2 = vector3.z

		        [instruction error - managed method being called is null]
		          = single2.

		        System.Single single3 = Unity.Mathematics.math.length()

		        Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalize()
		        System.Single single4 = float32.z
		        analogValue3 = single3
		        single3 = analogValue3
		        analogValue3 = single3

		        Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalize()
		        System.Single single5 = float33.z
		        analogValue3 = single3
		        analogValue3 = single3
		        analogValue3 = single3
		        single3 = analogValue3
		        single3 = analogValue3
		        single3 = single5

		        Unity.Assertions.Assert.IsTrue()
		        this.lastValidAimDirection.z = single5

		        T item2 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        [instruction error - managed method being called is null]
		        ulong local65 = 0
		          = translation.
		        System.Int32 4 = 4

		        System.Single analogValue5 = .GetAnalogValue(4) //(AnalogInput inputType)
		        System.Int32 8 = 8

		        System.Single analogValue6 = .GetAnalogValue(8) //(AnalogInput inputType)
		        ulong local70 = 0

		        System.Single single6 = Unity.Mathematics.math.length()

		        if (single6 > 0.15000000596046448)
                    goto INSN_181972320
                endif

		        INSN_181972320:
		        ulong local74 = 0

		        Unity.Mathematics.float3 float34 = Unity.Mathematics.math.normalizesafe()
		        System.Single single7 = float34.z

		        System.Single single8 = Unity.Mathematics.math.length(local74) //(float3 x)
		        single3 = single8

		        Unity.Mathematics.float3 float35 = Unity.Mathematics.math.normalizesafe()
		        System.Single single9 = float35.z

		        [instruction error - managed method being called is null]
		          = single9.

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.LookRotation()

		        [instruction error - managed method being called is null]
		          = single7.

		        UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single10 = vector32.z

		        [instruction error - managed method being called is null]
		          = single10.

		        Unity.Assertions.Assert.IsTrue()
		        this.lastValidAimDirection.z = analogValue6

		        Unity.Mathematics.float3 float36 = Unity.Mathematics.math.normalize()
		        System.Single single11 = this.inputState.MouseWorldPosition.z
		        single3 = analogValue3

		        [instruction error - managed method being called is null]
		          = single11.

		        [instruction error - managed method being called is null]
		          = single11.

		        Unity.Mathematics.float3 float37 = Unity.Mathematics.math.normalizesafe()
		        System.Single single12 = float37.z

		        [instruction error - managed method being called is null]
		          = single12.
		          = local106 * .
		        ulong local110 = 0
		        ProjectM.InputFlag inputsPressedInThisContext = this.inputState.InputsPressedInThisContext
		        this.inputState.InputsPressed = inputsPressedInThisContext

		        System.Boolean boolean4 = .TryGetSyncedEntity(local74) //(Entity& entity)

		        if (boolean4 == False)
                    goto INSN_181972ADF
                endif
		        Unity.Entities.Entity localCharacter = this.localCharacter

		        System.Boolean boolean5 = .HasComponent(localCharacter) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_181972A17
                endif

		        T item3 = .Item
		          = .
		          = .

		        if (item3 == 0)
                    goto INSN_181972A17
                endif
		          = .

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_181972A17
                endif

		        ProjectM.Network.NetworkId item4 = .Item

		        INSN_181972A17:

		        System.Boolean boolean7 = .HasComponent()

		        if (boolean7 == False)
                    goto INSN_181972ADF
                endif
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = constant158
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = constant158
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = constant158
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = constant158
		        this._ComponentDataFromEntity_EntityInput_1 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = constant159
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = constant159
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_EntityInput_1 = constant159
		        this._ComponentDataFromEntity_EntityInput_1 = local110

		        INSN_181972ADF:
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = constant162
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = constant162
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = constant162
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = constant162
		        this._ComponentDataFromEntity_Picker_2 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = constant164
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = constant164
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = local110
		          = boolean7.
		        this._ComponentDataFromEntity_Picker_2 = constant164
		        this._ComponentDataFromEntity_Picker_2 = local110

		        .set_Item()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs
	System.Void ReadFromDisplayClass(ProjectM.GameplayInputSystem/<>c__DisplayClass11_0& displayClass)
		System.Boolean isAutoMoving = displayClass.isAutoMoving
		ProjectM.InputState lastInputState = displayClass.lastInputState
		this.isAutoMoving = isAutoMoving
		ProjectM.InputFlag inputsDown = displayClass.lastInputState.InputsDown
		System.Boolean resetMovementCameraDirection = displayClass.resetMovementCameraDirection
		this.lastInputState = lastInputState
		this.resetMovementCameraDirection = resetMovementCameraDirection
		ProjectM.InputFlag inputsUpInThisContext = displayClass.lastInputState.InputsUpInThisContext
		System.Single single = displayClass.lastValidAimDirection.z
		this. = inputsDown
		ProjectM.InputFlag inputsPressedInThisContext = displayClass.lastInputState.InputsPressedInThisContext
		this. = inputsUpInThisContext
		System.Single single2 = displayClass.lastInputState.MouseWorldPosition.z
		this. = inputsPressedInThisContext
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = displayClass.lastInputState.MouseWorldPositionPlayerPlane
		this. = single2
		System.Single single3 = displayClass.lastInputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this. = mouseWorldPositionPlayerPlane
		  = displayClass.
		this. = single3
		  = displayClass.
		this. = mouseWorldPositionPlayerPlane
		ProjectM.InputFlag inputsDown2 = displayClass.inputState.InputsDown
		this. = single3
		ProjectM.InputState inputState = displayClass.inputState
		this.inputState = inputState
		ProjectM.InputFlag inputsUpInThisContext2 = displayClass.inputState.InputsUpInThisContext
		this.inputState.InputsDown = inputsDown2
		ProjectM.InputFlag inputsPressedInThisContext2 = displayClass.inputState.InputsPressedInThisContext
		this.inputState.InputsUpInThisContext = inputsUpInThisContext2
		System.Single single4 = displayClass.inputState.MouseWorldPosition.z
		this.inputState.InputsPressedInThisContext = inputsPressedInThisContext2
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane2 = displayClass.inputState.MouseWorldPositionPlayerPlane
		this.inputState.MouseWorldPosition.z = single4
		System.Single single5 = displayClass.inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this.inputState.MouseWorldPositionPlayerPlane = mouseWorldPositionPlayerPlane2
		  = displayClass.
		this.inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = single5
		  = displayClass.
		this. = mouseWorldPositionPlayerPlane2
		this. = single5
		this.lastValidAimDirection.z = single
		this.collisionWorld = single5
		this.collisionWorld = mouseWorldPositionPlayerPlane2
		this.collisionWorld = single5
		this.collisionWorld = mouseWorldPositionPlayerPlane2
		this.collisionWorld = single5
		this.collisionWorld = mouseWorldPositionPlayerPlane2
		this.collisionWorld = single5
		this.collisionWorld = single5
		this.collisionWorld = mouseWorldPositionPlayerPlane2
		this.collisionWorld = single5
		this.collisionWorld = mouseWorldPositionPlayerPlane2
		this.collisionWorld = single5
		this.collisionWorld = mouseWorldPositionPlayerPlane2
		Unity.Entities.Entity localCharacter = displayClass.localCharacter
		this.collisionWorld = single5
		this.localCharacter = localCharacter
		this.collisionWorld = mouseWorldPositionPlayerPlane2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs
	System.Void WriteToDisplayClass(ProjectM.GameplayInputSystem/<>c__DisplayClass11_0& displayClass)
		System.Boolean isAutoMoving = this.isAutoMoving
		displayClass.isAutoMoving = isAutoMoving
		  = this.
		System.Boolean resetMovementCameraDirection = this.resetMovementCameraDirection
		displayClass.lastInputState = constant1
		displayClass.resetMovementCameraDirection = resetMovementCameraDirection
		  = this.
		System.Single single = this.lastValidAimDirection.z
		displayClass.lastInputState.InputsDown = 
		  = this.
		displayClass.lastInputState.InputsUpInThisContext = constant1
		  = this.
		displayClass.lastInputState.InputsPressedInThisContext = 
		  = this.
		displayClass.lastInputState.MouseWorldPosition.z = constant1
		  = this.
		displayClass.lastInputState.MouseWorldPositionPlayerPlane = 
		  = this.
		displayClass.lastInputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = constant1
		  = this.
		displayClass. = 
		ProjectM.InputFlag inputsDown = this.inputState.InputsDown
		displayClass. = constant1
		ProjectM.InputState inputState = this.inputState
		displayClass.inputState = inputState
		ProjectM.InputFlag inputsUpInThisContext = this.inputState.InputsUpInThisContext
		displayClass.inputState.InputsDown = inputsDown
		ProjectM.InputFlag inputsPressedInThisContext = this.inputState.InputsPressedInThisContext
		displayClass.inputState.InputsUpInThisContext = inputsUpInThisContext
		System.Single single2 = this.inputState.MouseWorldPosition.z
		displayClass.inputState.InputsPressedInThisContext = inputsPressedInThisContext
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = this.inputState.MouseWorldPositionPlayerPlane
		displayClass.inputState.MouseWorldPosition.z = single2
		System.Single single3 = this.inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		displayClass.inputState.MouseWorldPositionPlayerPlane = mouseWorldPositionPlayerPlane
		  = this.
		displayClass.inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = single3
		  = this.
		displayClass. = mouseWorldPositionPlayerPlane
		displayClass. = single3
		displayClass.lastValidAimDirection.z = single
		displayClass.collisionWorld = single3
		displayClass.collisionWorld = mouseWorldPositionPlayerPlane
		displayClass.collisionWorld = single3
		displayClass.collisionWorld = mouseWorldPositionPlayerPlane
		displayClass.collisionWorld = single3
		displayClass.collisionWorld = mouseWorldPositionPlayerPlane
		displayClass.collisionWorld = single3
		displayClass.collisionWorld = single3
		displayClass.collisionWorld = mouseWorldPositionPlayerPlane
		displayClass.collisionWorld = single3
		displayClass.collisionWorld = mouseWorldPositionPlayerPlane
		displayClass.collisionWorld = single3
		displayClass.collisionWorld = mouseWorldPositionPlayerPlane
		Unity.Entities.Entity localCharacter = this.localCharacter
		displayClass.collisionWorld = single3
		displayClass.localCharacter = localCharacter
		displayClass.collisionWorld = mouseWorldPositionPlayerPlane
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CameraUser cameraUser = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs
	System.Void ScheduleTimeInitialize(ProjectM.GameplayInputSystem componentSystem, ProjectM.GameplayInputSystem/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GameplayInputSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.HybridCameraData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.HybridCameraData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_HybridCameraData_0 = constant14
		this._ComponentDataFromEntity_HybridCameraData_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityInput_1 = constant18
		this._ComponentDataFromEntity_EntityInput_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Picker> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Picker>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Picker_2 = constant22
		this._ComponentDataFromEntity_Picker_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_NetworkId_3 = constant24
		this._ComponentDataFromEntity_NetworkId_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs/ProjectM.RunWithoutJobSystem_00001299$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs <>c__DisplayClass_UpdatePlayerInputs = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GameplayInputSystem/ProjectM.<>c__DisplayClass_UpdatePlayerInputs>()
		return


