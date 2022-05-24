Type: <>c__DisplayClass_UpdateParticleState


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ParticleSettings particleSettings, ProjectM.Sequencer.SequencerParticle& particleState, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, Unity.Transforms.NonUniformScale& scale)
		. = 18446744073709551614
		ulong local7 = 0
		ulong local9 = 0
		  = particleState.
		  = particleState.
		  = particleState.
		UnityEngine.Transform transform = particleSettings.Transform

		[instruction error - managed method being called is null]
		  = local7.

		[instruction error - managed method being called is null]

		transform.SetPositionAndRotation()

		if (transform == 0)

		    if (transform == 0)

		        if (transform == 0)
                    goto INSN_182039A1C
                endif
		    endif
            
		    UnityEngine.Transform transform2 = particleSettings.Transform

		    [instruction error - managed method being called is null]
		      = local7.

		    transform2.set_localScale()

		    INSN_182039A1C:

		    if (local7 != 0)
                goto INSN_182039BC4
            endif
		    ulong local22 = 0
		    ulong local23 = 0
		    ProjectM.ParticleSettings/ParticleSetting[] particleSystems = particleSettings.ParticleSystems
		    System.Int32 length = particleSystems.Length

		    if (local23 >= length)
                goto INSN_182039A8C
            endif
		    local22 += 2
		    local22 += local22
		    ulong local27 = 0

		    particleSystems.Play(local27) //(Boolean withChildren)
		    local22 += 1

		    INSN_182039A8C:
		      = local22.

		    particleSettings.GetComponentsInChildren<ProjectM.Presentation.Trails.TrailEmitter>(local22) //(List`1 results)
		      = local22.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_182039B22
            endif

		    local7.Play()

		    INSN_182039B22:
		    local9 += 1
		    ulong local34 = 0

		    .Dispose()

		    if (local9 != 0)
                goto INSN_18203A902
            endif

		    if (local9 == 0)
                goto INSN_182039BAE
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182039BAE:
		    System.Int64 local37 = 1

		    INSN_182039BC4:
		    System.Int64 local38 = 1

		    if (local37 != 2)
                goto INSN_182039EC7
            endif
		    ulong local39 = 0
		    ulong local40 = 0

		    if (local40 >= local37)
                goto INSN_182039C5C
            endif
		    local39 += 2
		    local39 += local39

		    if (local37 == 0)
                goto INSN_182039C40
            endif

		    .Stop()
		    local39 += 1

		    INSN_182039C40:
		    ulong local43 = 0
		    ulong local45 = 0

		    .Stop(local45, local43) //(Boolean withChildren, ParticleSystemStopBehavior stopBehavior)
		    local39 += 1

		    INSN_182039C5C:
		    ulong local46 = 0
		    ulong local47 = 0
		      = local39.

		    if (local47 >= local37)
                goto INSN_182039EB7
            endif
		    System.Int32 0 = 0

		    .Stop()

		    System.Boolean boolean2 = local48.HasBool("P_Killer") //(String name)

		    if (boolean2 != False)
                goto INSN_182039E9A
            endif

		    System.Boolean boolean3 = local48.HasFloat("seq Lifetime") //(String name)

		    if (boolean3 != False)
                goto INSN_182039D29
            endif

		    System.Boolean boolean4 = local48.HasFloat("seqG Lifetime") //(String name)

		    if (boolean4 == False)
                goto INSN_182039EAC
            endif

		    INSN_182039D29:

		    System.Single float = local48.GetFloat("seq Lifetime") //(String name)

		    if (float <= 10)
                goto INSN_182039EAC
            endif
		    System.Int64 local58 = 5
		    System.String[] local59 = new System.String[5]
		    local59[0] = "ParticleSetting VFX "

		    System.String name = local48.name
		    local59[1] = name
		    local59[2] = " in prefab "

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName()
		    local59[3] = debugName
		    local59[4] = " does not have the parameter required to delete it correctly."

		    System.String string = System.String.Concat(local59) //(String[] values)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		    local46 += 1

		    INSN_182039E9A:
		    ulong local70 = 0

		    local46.SetBool("P_Killer", local70) //(String name, Boolean b)

		    INSN_182039EAC:
		    local46 += 1

		    INSN_182039EB7:

		    INSN_182039EC7:

		    if (constant131 != 3)
                goto INSN_18203A5FE
            endif
		    ulong local71 = 0
		    ulong local72 = 0
		    ulong local73 = 0
		      = local46.

		    if (local73 >= constant131)
                goto INSN_18203A1A3
            endif
		    local72. = 

		    if ( != 0)
                goto INSN_18203A00E
            endif
		    System.Int32 1 = 1

		    System.String name2 = local46.name

		    Unity.Entities.EntityManager entityManager2 = local46.EntityManager

		    System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName()

		    INSN_18203A00E:

		    if ( >= float)
                goto INSN_18203A0D0
            endif
		      = name2.

		    if (float <= local34)
                goto INSN_18203A0C7
            endif
		      = name2.

		    System.Single single = UnityEngine.Mathf.Clamp01(float) //(Single value)

		    float.fadeFactor = single

		    INSN_18203A0C7:
		    debugName2 += 1

		    INSN_18203A0D0:

		    System.String name3 = float.name

		    Unity.Entities.EntityManager entityManager3 = float.EntityManager

		    System.String debugName3 = UnsafeEntityManagerUtility.GetDebugName()

		    System.String string2 = System.String.Format("Decal {0} in prefab {1} has been alive for longer than the overridden allowed Decal lifetime ({2}s) . This is likely a leak. Decal was force deleted.", name3, debugName3, debugName3) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		    ulong local93 = 0

		    INSN_18203A1A3:
		    ulong local94 = 0
		    ulong local95 = 0
		      = string2.

		    if (local95 >= string2)
                goto INSN_18203A210
            endif
		    System.Int32 2 = 2
		     += 2
		    ulong local97 = 0

		    System.Boolean isAlive = string2.IsAlive(local97) //(Boolean withChildren)

		    if (isAlive != False)
                goto INSN_18203A200
            endif
		    local94 += 1

		    INSN_18203A200:
		    System.Int64 local99 = 1

		    INSN_18203A210:
		    ulong local100 = 0
		      = string2.

		    if (local100 >= isAlive)
                goto INSN_18203A88D
            endif
		    System.Int32 0 = 0
		    string2. = single
		    System.Int32 0 = 0

		    if ( == 1)
                goto INSN_18203A86A
            endif

		    if (single >= )
                goto INSN_18203A896
            endif

		    if (single >= 10)
                goto INSN_18203A690
            endif
		    System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		    list..ctor()

		    list.GetParticleSystemNames(list) //(List`1 names)

		    System.Int32 aliveParticleCount = list.aliveParticleCount

		    System.String string3 = System.String.Format("
            Total Alive Particles: {0}", aliveParticleCount) //(String format, Object arg0)

		    System.String string4 = System.String.Concat("--DEBUG OUTPUT VFX START--", string3) //(String str0, String str1)
		    ulong local109 = 0

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_18203A4BC
            endif
		    local109 += 1
		    System.Int32 0 = 0

		    UnityEngine.VFX.VFXParticleSystemInfo particleSystemInfo = .GetParticleSystemInfo()

		    System.String string5 = System.String.Format("
            {0}. {1} ({2} alive particles)", local116, local7, local116) //(String format, Object arg0, Object arg1, Object arg2)

		    System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)

		    INSN_18203A4BC:
		    local36 += 1

		    .Dispose()

		    if (local36 != 0)
                goto INSN_18203AACB
            endif

		    if (local36 == 0)
                goto INSN_18203A572
            endif
		    System.Int32 local122 = local36 - 1

		    INSN_18203A572:

		    System.String string7 = System.String.Concat(string6, "
            --DEBUG OUTPUT VFX END--") //(String str0, String str1)

		    UnityEngine.Debug.Log(string7) //(Object message)
		    System.Int32 0 = 0

		    System.Int32 aliveParticleCount2 = string7.aliveParticleCount

		    if (aliveParticleCount2 <= 0)
                goto INSN_18203A881
            endif

		    INSN_18203A5FE:

		    UnityEngine.GameObject gameObject = .gameObject

		    string7.DestroyParticle()
		    return

		    INSN_18203A690:
		    System.Int64 local131 = 7
		    System.String[] local132 = new System.String[7]
		    local132[0] = "Visual Effect "
		    System.String string8 = local132[string6]

		    System.String name4 = string8.name
		    local132[1] = name4
		    local132[2] = " in prefab "

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    System.String debugName4 = UnsafeEntityManagerUtility.GetDebugName()
		    local132[3] = debugName4
		    local132[4] = " has been alive for longer than the allowed VFX lifetime ("

		    System.String string9 = .ToString()
		    local132[5] = string9
		    local132[6] = "s) . This is likely a leak. VFX was force deleted."

		    System.String string10 = System.String.Concat(local132) //(String[] values)

		    UnityEngine.Debug.LogError(string10) //(Object message)

		    INSN_18203A86A:
		    ulong local146 = 0
		    string9 += 1

		    INSN_18203A881:
		    string9 += 1

		    INSN_18203A88D:

		    if (local146 != 0)
                goto INSN_18203A5FE
            endif

		    INSN_18203A896:

		    UnityEngine.GameObject gameObject2 = .gameObject

		    string10.DestroyParticle()
		    throw new System.NullReferenceException()

		    INSN_18203A902:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.ParticleLifetimeSystem/<>c__DisplayClass15_0& displayClass)
		ProjectM.Sequencer.ParticleLifetimeSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		System.Single deltaTime = displayClass.deltaTime
		this.commandBuffer = commandBuffer
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState
	System.Void WriteToDisplayClass(ProjectM.Sequencer.ParticleLifetimeSystem/<>c__DisplayClass15_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		System.Single deltaTime = this.deltaTime
		displayClass.commandBuffer = commandBuffer
		displayClass.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ParticleSettings particleSettings = .For(local5) //(Int32 i)

		    ProjectM.Sequencer.SequencerParticle sequencerParticle = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    Unity.Transforms.NonUniformScale nonUniformScale = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.ParticleLifetimeSystem componentSystem, ProjectM.Sequencer.ParticleLifetimeSystem/<>c__DisplayClass15_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ParticleLifetimeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass15_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState <>c__DisplayClass_UpdateParticleState = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateParticleState>()
		return


