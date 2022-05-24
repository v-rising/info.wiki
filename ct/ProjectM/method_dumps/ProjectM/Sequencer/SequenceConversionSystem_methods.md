Type: SequenceConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	ProjectM.SequenceGUID AddSequence(UnityEngine.Object creator, ProjectM.Sequencer.SequenceEditorObject sequenceAsset, ProjectM.Sequencer.SequenceNodeOverrideData overrideData)
		System.String _Guid = sequenceAsset._Guid

		System.Int32 hashCode = _Guid.GetHashCode()
		System.Int32 _HashVersion = sequenceAsset._HashVersion
		_HashVersion += hashCode

		if (overrideData != 0)

		    System.Boolean boolean = overrideData.HasOverrides(sequenceAsset) //(SequenceEditorObject sequence)

		    if (boolean != False)

		        System.Int32 deterministicHash = overrideData.GetDeterministicHash(creator) //(Object sourceAsset)
		        System.Int64 local12 = _HashVersion * 0x5AAAAAD7
		        deterministicHash -= local12
		        _HashVersion = deterministicHash
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.SequenceConversionSystem/CreateData> _SequencesToConvert = this._SequencesToConvert

		    _SequencesToConvert.set_Item()
		    return sequenceAsset
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	ProjectM.SequenceGUID AddSequenceWithCreatData(ProjectM.Sequencer.SequenceConversionSystem/CreateData createData)
		ProjectM.Sequencer.SequenceNodeOverrideData overrideData = createData.OverrideData
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.SequenceConversionSystem/CreateData> _SequencesToConvert = this._SequencesToConvert

		_SequencesToConvert.set_Item()
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 84 = 84
		ulong local6 = 0
		System.Int32 84 = 84
		ulong local8 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.SequenceConversionSystem/CreateData> _SequencesToConvert = this._SequencesToConvert

		System.Int32 count = _SequencesToConvert.Count

		if (count != 0)

		    Unity.Entities.World world = base.World

		    ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()
		    UnityEngine.GameObject terrain = existingSystem.Terrain
		    ulong local16 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(terrain, local16) //(Object x, Object y)

		    if (boolean == False)
		        Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[11]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'CreateSequence' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        local18[0] = componentType

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'PrefabGUID' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		        local18[1] = componentType2

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'SequenceInstance' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		        local18[2] = componentType3

		        System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Translation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		        local18[3] = componentType4

		        System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Rotation' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		        local18[4] = componentType5

		        System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Attach' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		        local18[5] = componentType6

		        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'DestroySequenceOnCompletion' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)
		        local18[6] = componentType7

		        System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'UsePullComponents' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)
		        local18[7] = componentType8

		        System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle9) //(Type type)
		        local18[8] = componentType9

		        System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'DestroyState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle10) //(Type type)
		        local18[9] = componentType10

		        System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'DestroyData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle11) //(Type type)
		        local18[10] = componentType11

		        ..ctor(local18) //(ComponentType[] componentType)
		        Unity.Entities.ComponentType[] local64 = new Unity.Entities.ComponentType[6]

		        System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'BlackboardElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle12) //(Type type)
		        local64[0] = componentType12

		        System.Type typeFromHandle13 = System.Type.GetTypeFromHandle({'DefaultBlackboardValueElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle13) //(Type type)
		        local64[1] = componentType13

		        System.Type typeFromHandle14 = System.Type.GetTypeFromHandle({'GraphProgramElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle14) //(Type type)
		        local64[2] = componentType14

		        System.Type typeFromHandle15 = System.Type.GetTypeFromHandle({'RunSetupGraphTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle15) //(Type type)
		        local64[3] = componentType15

		        System.Type typeFromHandle16 = System.Type.GetTypeFromHandle({'EventStateElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle16) //(Type type)
		        local64[4] = componentType16

		        System.Type typeFromHandle17 = System.Type.GetTypeFromHandle({'SequenceDebugInfo' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle17) //(Type type)
		        local64[5] = componentType17
		        ulong local89 = 0

		        ..ctor(local64) //(ComponentType[] componentType)

		        Unity.Entities.World world2 = .World

		        GameObjectConversionSystem existingSystem2 = world2.GetExistingSystem<GameObjectConversionSystem>()

		        System.Int32 count2 = world2.Count

		        ..ctor(count2, local89, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		        UnityEngine.Component safeAdditionalEntityCreationTarget = GameDataConversionUtilities.GetSafeAdditionalEntityCreationTarget()

		        .CreateAdditionalEntity(safeAdditionalEntityCreationTarget, local1) //(Component component, NativeArray`1 outEntities)

		        System.Collections.Generic.Dictionary`2/KeyCollection<TKey,TValue> keys = .Keys

		        System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)

		            TValue item = .Item
		              = .

		            Unity.Entities.EntityManager dstEntityManager = .DstEntityManager

		            .AddComponents(local1, local1) //(Entity entity, ComponentTypes types)

		            Unity.Entities.EntityManager dstEntityManager2 = .DstEntityManager

		            .AddComponents(local1, local1) //(Entity entity, ComponentTypes types)

		            Unity.Entities.EntityManager dstEntityManager3 = .DstEntityManager

		            .SetComponentData<ProjectM.PrefabGUID>(local1, local1) //(Entity entity, T componentData)

		            [instruction error - managed method being called is null]
		              = .

		            [instruction error - managed method being called is null]

		            System.String name = local103.name

		            Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString64.
		            System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		            System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014

		            System.String name2 = .name

		            Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString642.
		            System.Byte byte00143 = fixedString642.bytes.offset0016.byte0014
		            System.Byte byte00144 = fixedString642.bytes.offset0032.byte0014

		            if (constant185 != 0)

		                System.Boolean boolean3 = .TryGetComponent<ProjectM.PrefabGuidComponent>(local3) //(T& component)

		                if (boolean3 != False)

		                    System.Int32 index = local3.Index
		                endif
                        

		                if (GameObject == 0)
                            goto INSN_182E6C86D
                        endif

		                System.Boolean boolean4 = .TryGetComponent<ProjectM.PrefabGuidComponent>(local3) //(T& component)

		                if (boolean4 == False)
                            goto INSN_182E6C86D
                        endif

		                System.Int32 index2 = local3.Index

		                INSN_182E6C86D:

		                Unity.Entities.EntityManager dstEntityManager4 = .DstEntityManager

		                .SetComponentData<Stunlock.Sequencer.SequenceDebugInfo>()

		                Unity.Entities.EntityManager dstEntityManager5 = .DstEntityManager
		                ProjectM.WorldType[] local140 = new ProjectM.WorldType[1]
		                local140[0] = 4

		                ProjectM.ConversionUtilities.StripEntityFromWorldsExcept(dstEntityManager5, local1, local140) //(EntityManager dstManager, Entity entity, WorldType[] worlds)

		                if (constant209 != 0)
                            goto INSN_182E6CC86
                        endif
		                ulong local142 = 0

		                System.String name3 = local103.name

		                System.String string = System.String.Concat("(Sequence)", name3) //(String str0, String str1)
		                  = .

		                ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		                GameDataConversionUtilities.RegisterPrefab()

		                System.String name4 = local103.name

		                if (local142 != 0)
                            goto INSN_182E6CA64
                        endif
		                ProjectM.Sequencer.SequenceNodeOverrideData sequenceNodeOverrideData = new ProjectM.Sequencer.SequenceNodeOverrideData()

		                sequenceNodeOverrideData..ctor()

		                INSN_182E6CA64:

		                System.String string2 = .ToString()

		                Stunlock.Sequencer.SequenceBuilder sequenceBuilder = .ConvertSequenceAssetToSequenceBuilder()

		                if (sequenceBuilder != 0)
		                    Stunlock.Sequencer.BlackboardBuilder blackboardBuilder = sequenceBuilder.BlackboardBuilder

		                    Unity.Entities.EntityManager dstEntityManager6 = .DstEntityManager

		                    Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.DefaultBlackboardValueElement> buffer = .GetBuffer<Stunlock.Sequencer.DefaultBlackboardValueElement>()
		                      = .

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                    System.Boolean boolean5 = .MoveNext()

		                    if (boolean5 == False)
                                goto INSN_182E6CE0E
                            endif

		                    if ( != 2)
                                goto INSN_182E6CB40
                            endif
		                      = local4.
		                    System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameterMapper> blackboardParameters = sequenceNodeOverrideData.BlackboardParameters

		                    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		                    T current = enumerator3.current
		                      = enumerator3.

		                    System.Boolean boolean6 = .MoveNext()

		                    if (boolean6 == False)
                                goto INSN_182E6CCC3
                            endif
		                      = local4.

		                    System.Boolean boolean7 = System.String.op_Inequality()

		                    if (boolean7 != False)
                                goto INSN_182E6CBE0
                            endif

		                    System.String parameterGuidForParent = blackboardBuilder.GetParameterGuidForParent()

		                    System.Boolean boolean8 = blackboardBuilder.HasRegister(parameterGuidForParent) //(String guid)

		                    if (boolean8 == False)
                                goto INSN_182E6CBE0
                            endif

		                    if ( == 0)
                                goto INSN_182E6CBE0
                            endif
		                    local3 += 1

		                    INSN_182E6CC86:

		                    System.Boolean boolean9 = sequenceNodeOverrideData.HasOverrides()

		                    if (boolean9 == False)
                                goto INSN_182E6C99A
                            endif

		                    System.String name5 = blackboardBuilder.name

		                    System.String string3 = System.String.Concat("(Sequence)", name5) //(String str0, String str1)

		                    INSN_182E6CCC3:
		                    local3 += 1

		                    .Dispose()

		                    if (local3 != 0)
                                goto INSN_182E6D976
                            endif

		                    if (local3 == 0)
                                goto INSN_182E6CD67
                            endif
		                    System.Int32 -1 = 4294967295

		                    INSN_182E6CD67:
		                      = local4.

		                    System.String registerName = blackboardBuilder.GetRegisterName()

		                    Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		                      = fixedString643.
		                    System.Byte byte00145 = fixedString643.bytes.offset0016.byte0014
		                      = local4.

		                    Stunlock.Sequencer.BlackboardRegisterType registerType = blackboardBuilder.GetRegisterType(registerName) //(String guid)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	Stunlock.Sequencer.SequenceBuilder ConvertSequenceAssetToSequenceBuilder(ProjectM.Sequencer.SequenceEditorObject sequenceAsset, ProjectM.Sequencer.SequenceNodeOverrideData overrideData, System.String creatorName)
		ulong local5 = 0
		ulong local6 = 0

		sequenceAsset.ValidateVersion()
		Stunlock.Sequencer.BlackboardBuilder blackboardBuilder = new Stunlock.Sequencer.BlackboardBuilder()

		blackboardBuilder..ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.BlackboardParameter> _Blackboard = sequenceAsset._Blackboard

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local5.

		    System.String parameterGuidForParent = blackboardBuilder.GetParameterGuidForParent()
		      = local5.
		      = local5.
		      = local5.

		    System.Int32 int32 = blackboardBuilder.AddRegisterWithName()
		endif
        
		ulong local20 = 0

		.Dispose()

		if (local19 != 0)
            goto INSN_182E6B6C5
        endif

		Stunlock.Sequencer.SequencerEventBuilder sequencerEventBuilder = .ConvertNodes()

		if (sequencerEventBuilder == 0)
            goto INSN_182E6B69E
        endif
		Stunlock.Sequencer.SequenceBuilder sequenceBuilder = new Stunlock.Sequencer.SequenceBuilder()
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local24 = 0

		sequenceBuilder.Dispose()
		sequenceBuilder.SequenceAssetGuid = "N/A"
		sequenceBuilder.RootNode = sequencerEventBuilder
		sequenceBuilder.BlackboardBuilder = blackboardBuilder
		sequenceBuilder.PlayInFlyMode = local19
		sequenceBuilder.PlayOnStealthedUnits = 0

		INSN_182E6B69E:
		return sequenceBuilder
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182E6B6C5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	Stunlock.Sequencer.SequencerEventBuilder ConvertNodes(ProjectM.Sequencer.SequenceEditorNode node, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, ProjectM.Sequencer.SequenceNodeOverrideData overrideData, System.String creatorName)
		ulong local7 = 0
		System.Int32 96 = 96
		System.Int32 96 = 96
		ulong local10 = 0
		System.Int32 96 = 96
		ulong local12 = 0
		ulong local13 = 0

		if (node._Enabled != local12)

		    ProjectM.Sequencer.NodeStatus nodeStatus = node.GetNodeStatus()

		    if (nodeStatus != 2)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == SequenceEditorNode_FlowNode)
		        else
		            ulong local16 = 0
		        endif
                

		        if (node == 0)
                    goto INSN_182E66502
                endif
		        Stunlock.Sequencer.FlowEventBuilder flowEventBuilder = new Stunlock.Sequencer.FlowEventBuilder()

		        flowEventBuilder..ctor()
		          = node.
		        flowEventBuilder.SpeedMode = flowEventBuilder
		          = node.
		        flowEventBuilder.Speed = 
		          = node.

		        Stunlock.Sequencer.BlackboardParameterBuilder blackboardParameterBuilder = ProjectM.Sequencer.SequenceConversionSystem.ConvertParameter()
		        flowEventBuilder.SpeedParameter = constant132
		          = node.
		        flowEventBuilder.FlowType = blackboardParameterBuilder
		          = node.
		        flowEventBuilder.PlayMode = blackboardParameterBuilder
		          = node.

		        Stunlock.Sequencer.BlackboardParameterBuilder blackboardParameterBuilder2 = ProjectM.Sequencer.SequenceConversionSystem.ConvertParameter()
		        flowEventBuilder.RepeatsParameter = constant136
		        ulong local25 = 0
		          = node.
		        flowEventBuilder.ConditionsEvaluationMode = blackboardParameterBuilder2
		          = node.
		          = blackboardParameterBuilder2.
		        Stunlock.Sequencer.ConditionBuilder[] local26 = new Stunlock.Sequencer.ConditionBuilder[local25]
		        flowEventBuilder.Conditions = local26
		          = node.
		        System.String animationCollectionGUID = overrideData.AnimationCollectionGUID

		        if (local13 >= animationCollectionGUID)
                    goto INSN_182E6636C
                endif
		        ulong local28 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        Stunlock.Sequencer.BlackboardParameterBuilder blackboardParameterBuilder3 = ProjectM.Sequencer.SequenceConversionSystem.ConvertParameter()

		        Stunlock.Sequencer.BlackboardParameterBuilder blackboardParameterBuilder4 = ProjectM.Sequencer.SequenceConversionSystem.ConvertParameter()
		        Stunlock.Sequencer.ConditionBuilder[] conditions = flowEventBuilder.Conditions
		        System.Int64 local38 = local13 * 56
		        local38. = local7
		        local38. = local7
		        local38. = local35
		         += local38
		        local13 += 1

		        INSN_182E6636C:
		        System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder> list = new System.Collections.Generic.List`1<Stunlock.Sequencer.SequencerEventBuilder>()

		        list..ctor()
		          = node.

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_182E6643A
                endif

		        Stunlock.Sequencer.SequencerEventBuilder sequencerEventBuilder = this.ConvertNodes()

		        if (sequencerEventBuilder == 0)
                    goto INSN_182E663E0
                endif

		        list.Add(sequencerEventBuilder) //(T item)

		        INSN_182E6643A:

		        .Dispose()

		        if (local13 != 0)
                    goto INSN_182E6AF02
                endif

		        if ( == 0)
                    goto INSN_182E6AED9
                endif

		        Stunlock.Sequencer.SequencerEventBuilder[] sequencerEventBuilderArray = list.ToArray()
		        flowEventBuilder.Children = sequencerEventBuilderArray
		        return flowEventBuilder

		        INSN_182E66502:
		        Stunlock.Sequencer.SequencerEventBuilder local48 = sequencerEventBuilderArray[21]

		        if ( != SequenceEditorNode_Particle)
                    goto INSN_182E6652B
                endif

		        INSN_182E6652B:
		        ulong local50 = 0

		        if (local13 == 0)
                    goto INSN_182E67B50
                endif
		          = local13.

		        ProjectM.Sequencer.ParticleNodeOverride particleOverrides = list.GetParticleOverrides()

		        if ( == local13)
                    goto INSN_182E665C5
                endif
		        UnityEngine.ParticleSystem particleSystem = particleOverrides.ParticleSystem
		        ulong local55 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(particleSystem, local55) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_182E665C5
                endif
		        UnityEngine.ParticleSystem particleSystem2 = particleOverrides.ParticleSystem

		        INSN_182E665C5:
		          = local13.
		        ulong local59 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(particleSystem, local59) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_182E6661C
                endif
		          = local13.

		        UnityEngine.GameObject gameObject = particleSystem.gameObject

		        INSN_182E6661C:
		        ulong local64 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Equality(gameObject, local64) //(Object x, Object y)

		        if (boolean4 != False)
                    goto INSN_182E6AED9
                endif
		        ProjectM.Sequencer.ParticleEventBuilder particleEventBuilder = new ProjectM.Sequencer.ParticleEventBuilder()

		        particleEventBuilder..ctor()

		        this.SetDurationData(blackboardBuilder, particleEventBuilder, local13, particleOverrides) //(BlackboardBuilder blackboardBuilder, SequencerEventBuilder outNode, SequenceEditorNode_WithDuration sequenceNode, SequenceNodeOverride overrideData)
		          = local13.

		        Stunlock.Sequencer.BlackboardParameterBuilder blackboardParameterBuilder5 = ProjectM.Sequencer.SequenceConversionSystem.ConvertParameter()
		        particleEventBuilder.PositionParameter = constant203
		          = local13.

		        Stunlock.Sequencer.BlackboardParameterBuilder blackboardParameterBuilder6 = ProjectM.Sequencer.SequenceConversionSystem.ConvertParameter()
		        particleEventBuilder.RotationParameter = constant207
		          = local13.

		        Stunlock.Sequencer.BlackboardParameterBuilder blackboardParameterBuilder7 = ProjectM.Sequencer.SequenceConversionSystem.ConvertParameter()
		        particleEventBuilder.OutputEntityParameter = constant211
		          = local13.

		        Stunlock.Sequencer.BlackboardParameterBuilder blackboardParameterBuilder8 = ProjectM.Sequencer.SequenceConversionSystem.ConvertParameter()
		        particleEventBuilder.ScaleParameter = constant215

		        if (particleOverrides.UseScale_Override == local13)
                    goto INSN_182E668A8
                endif
		        System.Single single = particleOverrides.Scale_Override.z

		        [instruction error - managed method being called is null]
		        System.Int32 3 = 3

		        System.String string = blackboardBuilder.AddConstant()
		        particleEventBuilder.ScaleParameter.Guid = string

		        INSN_182E668A8:
		        ulong local89 = 0

		        UnityEngine.VFX.VisualEffect[] componentsInChildren = gameObject.GetComponentsInChildren<UnityEngine.VFX.VisualEffect>(local89) //(Boolean includeInactive)

		        if (local13 >= componentsInChildren.Length)
                    goto INSN_182E678D8
                endif
		        UnityEngine.VFX.VisualEffect visualEffect = componentsInChildren[local13]

		        UnityEngine.VFX.VisualEffectAsset visualEffectAsset = visualEffect.visualEffectAsset
		        ulong local95 = 0

		        System.Boolean boolean5 = UnityEngine.Object.op_Equality(visualEffectAsset, local95) //(Object x, Object y)

		        if (boolean5 != False)
                    goto INSN_182E67869
                endif
		        System.Collections.Generic.List`1<UnityEngine.VFX.VFXExposedProperty> list2 = new System.Collections.Generic.List`1<UnityEngine.VFX.VFXExposedProperty>()

		        list2..ctor()

		        UnityEngine.VFX.VisualEffectAsset visualEffectAsset2 = visualEffect.visualEffectAsset

		        visualEffectAsset2.GetExposedProperties(list2) //(List`1 exposedProperties)

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		        T current = enumerator2.current

		        System.Boolean boolean6 = .MoveNext()

		        if (boolean6 == False)
                    goto INSN_182E677AE
                endif

		        System.Boolean boolean7 = .StartsWith("seq ") //(String value)

		        if (boolean7 != False)
                    goto INSN_182E66A49
                endif

		        System.Boolean boolean8 = current.StartsWith("seqG ") //(String value)

		        if (boolean8 == False)
                    goto INSN_182E669D0
                endif

		        INSN_182E66A49:

		        System.String name = visualEffect.name

		        System.String string2 = System.String.Concat()
		        ulong local113 = 0

		        if ( == local113)
                    goto INSN_182E66FAE
                endif
		          = local13.

		        System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectOverride> visualEffectParameters = .GetVisualEffectParameters()

		        System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		        T current2 = enumerator3.current
		          = enumerator3.
		          = enumerator3.

		        System.Boolean boolean9 = .MoveNext()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	System.Void SetDurationData(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.SequencerEventBuilder outNode, ProjectM.Sequencer.SequenceEditorNode_WithDuration sequenceNode, ProjectM.Sequencer.SequenceNodeOverride overrideData)
		System.Boolean _IsInfinite = sequenceNode._IsInfinite
		outNode.IsInfiniteDuration = _IsInfinite
		ProjectM.Sequencer.BlackboardParameterValue _DurationParameter = sequenceNode._DurationParameter

		System.String parameterGuidForParent = blackboardBuilder.GetParameterGuidForParent()

		System.String mappedGuidIfExists = blackboardBuilder.GetMappedGuidIfExists(parameterGuidForParent) //(String guid)

		System.Boolean boolean = blackboardBuilder.HasRegister(mappedGuidIfExists) //(String guid)

		if (boolean == False)
		    System.Int32 1 = 1

		    System.String string = blackboardBuilder.AddConstant()
		else
		endif
        
		outNode.DurationParameter = 0

		if (constant11 == 0)
            goto INSN_182E6DBBD
        endif

		Stunlock.Sequencer.SocketDefaultValue socketDefaultValue = Stunlock.Sequencer.SocketDefaultValue.op_Implicit()
		System.Int32 1 = 1

		System.String string2 = blackboardBuilder.AddConstant()
		outNode.DurationParameter.Guid = string2
		outNode.IsInfiniteDuration = False

		INSN_182E6DBBD:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	static Stunlock.Sequencer.BlackboardParameterBuilder ConvertParameter(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, ProjectM.Sequencer.BlackboardParameterValue parameterValue, Stunlock.Sequencer.BlackboardRegisterType type)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		System.String mappedGuidIfExists = parameterValue.GetMappedGuidIfExists(local3) //(String guid)

		System.Boolean boolean = parameterValue.HasRegister(mappedGuidIfExists) //(String guid)

		if (boolean == False)

		    System.String string = parameterValue.AddConstant()
		else
		endif
        
		blackboardBuilder. = 0
		return blackboardBuilder
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	System.Void AddNodesRecursive(ProjectM.Sequencer.SequenceEditorNode_Graph rootNode, ProjectM.Sequencer.SequenceGraphNode graphNode, Stunlock.Sequencer.GraphBuilder graphBuilder, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, System.Collections.Generic.HashSet`1<System.String> processedNodes)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.GraphNodeInSocket> _InSockets = graphNode._InSockets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean hasConnection = local6.HasConnection

		    if (hasConnection != False)
		          = local6.

		        System.Boolean boolean2 = local6.TryGetNodeByGuid()

		        if (boolean2 != False)
		              = local6.
		            ulong local18 = 0
		              = local6.

		            System.Int32 int32 = .AddRegisterWithName()
		              = local6.

		            System.Boolean boolean3 = .Contains(local18) //(T item)

		            if (boolean3 == False)
		                  = local6.

		                System.Boolean boolean4 = .Add(local18) //(T item)

		                this.AddNodesRecursive()
		            endif
                    
		            ulong local25 = 0
		              = local6.
		              = local6.

		            System.Int32 int322 = .AddRegisterWithName()
		              = local6.
		              = local6.

		            System.String connectionGuid = this.GetConnectionGuid(local6) //(GraphNodeInSocket inSocket)

		            this.AddDefaultValue()
		        endif
                
		        ulong local31 = 0

		        .Dispose()

		        if (constant96 != 0)
                    goto INSN_182E64F19
                endif
		          = local7.

		        if (local7 > 50)
                    goto INSN_182E654A0
                endif
		         += constant102
		          = local7.
		        ProjectM.Sequencer.Node_CopyBlackboardValue node_CopyBlackboardValue = new ProjectM.Sequencer.Node_CopyBlackboardValue()

		        node_CopyBlackboardValue..ctor()

		        .AddNode(node_CopyBlackboardValue) //(GraphNodeBase node)
		        return
		        System.String _InputGuid = node_CopyBlackboardValue._InputGuid
		        ProjectM.Sequencer.Node_LocalPlayerEntity node_LocalPlayerEntity = new ProjectM.Sequencer.Node_LocalPlayerEntity()

		        node_LocalPlayerEntity..ctor(_InputGuid) //(String output)
		          = _InputGuid.
		        System.String _OutputName = node_LocalPlayerEntity._OutputName
		        ProjectM.Sequencer.Node_CameraTargetEntity node_CameraTargetEntity = new ProjectM.Sequencer.Node_CameraTargetEntity()

		        node_CameraTargetEntity..ctor(_OutputName) //(String output)
		          = _OutputName.
		        System.String _OutputName2 = node_CameraTargetEntity._OutputName
		        ProjectM.Sequencer.Node_MousePosition node_MousePosition = new ProjectM.Sequencer.Node_MousePosition()

		        node_MousePosition..ctor(_OutputName2) //(String output)
		          = _OutputName2.
		        ulong local49 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = node_MousePosition.
		          = local49.
		          = _OutputName2.
		        ulong local50 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = node_MousePosition.

		        System.String connectionGuid2 = node_MousePosition.GetConnectionGuid()
		          = _OutputName2.

		        if ( > 1)
                    goto INSN_182E630F6
                endif
		        ulong local53 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E630F6:
		        System.Int32 m_stringLength = _OutputName2.m_stringLength
		          = m_stringLength.

		        System.String connectionGuid3 = node_MousePosition.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Add node_Add = new ProjectM.Sequencer.Node_Add()

		        node_Add..ctor()
		          = connectionGuid3.

		        if ( > 0)
                    goto INSN_182E6315A
                endif
		        ulong local58 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E6315A:
		        System.Int32 m_stringLength2 = connectionGuid2.m_stringLength
		          = m_stringLength2.
		          = local58.
		          = connectionGuid3.

		        if ( > 0)
                    goto INSN_182E6318A
                endif
		        ulong local60 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E6318A:
		        System.Int32 m_stringLength3 = connectionGuid2.m_stringLength
		          = m_stringLength3.

		        System.String connectionGuid4 = node_Add.GetConnectionGuid()
		          = connectionGuid3.

		        if ( > 1)
                    goto INSN_182E631BA
                endif
		        ulong local64 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E631BA:
		        System.Int32 m_stringLength4 = connectionGuid3.m_stringLength
		          = m_stringLength4.

		        System.String connectionGuid5 = node_Add.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Subtract node_Subtract = new ProjectM.Sequencer.Node_Subtract()

		        node_Subtract..ctor()
		          = connectionGuid5.

		        if ( > 0)
                    goto INSN_182E6321E
                endif
		        ulong local69 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E6321E:
		        System.Int32 m_stringLength5 = connectionGuid4.m_stringLength
		          = m_stringLength5.
		          = local69.
		          = connectionGuid5.

		        if ( > 0)
                    goto INSN_182E6324E
                endif
		        ulong local71 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E6324E:
		        System.Int32 m_stringLength6 = connectionGuid4.m_stringLength
		          = m_stringLength6.

		        System.String connectionGuid6 = node_Subtract.GetConnectionGuid()
		          = connectionGuid5.

		        if ( > 1)
                    goto INSN_182E6327E
                endif
		        ulong local75 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E6327E:
		        System.Int32 m_stringLength7 = connectionGuid5.m_stringLength
		          = m_stringLength7.

		        System.String connectionGuid7 = node_Subtract.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Multiply node_Multiply = new ProjectM.Sequencer.Node_Multiply()

		        node_Multiply..ctor()
		          = connectionGuid7.

		        if ( > 0)
                    goto INSN_182E632E2
                endif
		        ulong local80 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E632E2:
		        System.Int32 m_stringLength8 = connectionGuid6.m_stringLength
		          = m_stringLength8.
		          = local80.
		          = connectionGuid7.

		        if ( > 0)
                    goto INSN_182E63312
                endif
		        ulong local82 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63312:
		        System.Int32 m_stringLength9 = connectionGuid6.m_stringLength
		          = m_stringLength9.

		        System.String connectionGuid8 = node_Multiply.GetConnectionGuid()
		          = connectionGuid7.

		        if ( > 1)
                    goto INSN_182E63342
                endif
		        ulong local86 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63342:
		        System.Int32 m_stringLength10 = connectionGuid7.m_stringLength
		          = m_stringLength10.

		        System.String connectionGuid9 = node_Multiply.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Divide node_Divide = new ProjectM.Sequencer.Node_Divide()

		        node_Divide..ctor()
		          = connectionGuid9.

		        if ( > 0)
                    goto INSN_182E633A6
                endif
		        ulong local91 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E633A6:
		        System.Int32 m_stringLength11 = connectionGuid8.m_stringLength
		          = m_stringLength11.
		          = local91.
		          = connectionGuid9.

		        if ( > 0)
                    goto INSN_182E633D5
                endif
		        ulong local93 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E633D5:
		        System.Int32 m_stringLength12 = connectionGuid9.m_stringLength
		          = m_stringLength12.

		        System.String connectionGuid10 = node_Divide.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Invert node_Invert = new ProjectM.Sequencer.Node_Invert()

		        node_Invert..ctor(connectionGuid8, connectionGuid10) //(String output, String input)
		          = connectionGuid10.

		        if ( > 0)
                    goto INSN_182E63434
                endif
		        ulong local99 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63434:
		        System.Int32 m_stringLength13 = connectionGuid8.m_stringLength
		          = m_stringLength13.
		          = local99.
		          = connectionGuid10.

		        if ( > 0)
                    goto INSN_182E63463
                endif
		        ulong local101 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63463:
		        System.Int32 m_stringLength14 = connectionGuid10.m_stringLength
		          = m_stringLength14.

		        System.String connectionGuid11 = node_Invert.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Abs node_Abs = new ProjectM.Sequencer.Node_Abs()

		        node_Abs..ctor(connectionGuid8, connectionGuid11) //(String output, String input)
		          = connectionGuid11.

		        if ( > 0)
                    goto INSN_182E634C2
                endif
		        ulong local107 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E634C2:
		        System.Int32 m_stringLength15 = connectionGuid8.m_stringLength
		          = m_stringLength15.

		        System.String connectionGuid12 = node_Abs.GetConnectionGuid()
		          = connectionGuid11.

		        if ( > 1)
                    goto INSN_182E634F3
                endif
		        ulong local111 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E634F3:
		        System.Int32 m_stringLength16 = connectionGuid8.m_stringLength
		          = m_stringLength16.

		        System.String connectionGuid13 = node_Abs.GetConnectionGuid()
		          = connectionGuid11.

		        if ( > 2)
                    goto INSN_182E63524
                endif
		        ulong local115 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63524:
		        System.Int32 m_stringLength17 = connectionGuid8.m_stringLength
		          = m_stringLength17.

		        System.String connectionGuid14 = node_Abs.GetConnectionGuid()
		          = connectionGuid11.

		        if ( > 0)
                    goto INSN_182E63554
                endif
		        ulong local119 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63554:
		        System.Int32 m_stringLength18 = connectionGuid11.m_stringLength
		          = m_stringLength18.
		        System.Int32 m_stringLength19 = connectionGuid11.m_stringLength
		        ProjectM.Sequencer.Node_Lerp node_Lerp = new ProjectM.Sequencer.Node_Lerp()

		        node_Lerp..ctor()
		          = m_stringLength19.

		        System.String connectionGuid15 = node_Lerp.GetConnectionGuid()
		          = m_stringLength19.

		        System.String connectionGuid16 = node_Lerp.GetConnectionGuid()
		          = m_stringLength19.
		        System.Int32 m_stringLength20 = connectionGuid16.m_stringLength
		        ProjectM.Sequencer.Node_RotateVector node_RotateVector = new ProjectM.Sequencer.Node_RotateVector()

		        node_RotateVector..ctor()
		          = m_stringLength20.

		        if ( > 0)
                    goto INSN_182E63672
                endif
		        ulong local132 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63672:
		        System.Int32 m_stringLength21 = connectionGuid16.m_stringLength
		          = m_stringLength21.
		          = local132.
		          = m_stringLength20.

		        if ( > 0)
                    goto INSN_182E636A2
                endif
		        ulong local134 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E636A2:
		        System.Int32 m_stringLength22 = connectionGuid16.m_stringLength
		          = m_stringLength22.

		        System.String connectionGuid17 = node_RotateVector.GetConnectionGuid()
		          = m_stringLength20.

		        if ( > 1)
                    goto INSN_182E636D2
                endif
		        ulong local138 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E636D2:
		          = m_stringLength20.
		          = local138.

		        System.String connectionGuid18 = node_RotateVector.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Min node_Min = new ProjectM.Sequencer.Node_Min()

		        node_Min..ctor(connectionGuid15, connectionGuid17, connectionGuid18) //(String output, String input1, String input2)
		          = connectionGuid18.

		        if ( > 0)
                    goto INSN_182E63736
                endif
		        ulong local142 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63736:
		        System.Int32 m_stringLength23 = connectionGuid17.m_stringLength
		          = m_stringLength23.
		          = local142.
		          = connectionGuid18.

		        if ( > 0)
                    goto INSN_182E63766
                endif
		        ulong local144 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63766:
		        System.Int32 m_stringLength24 = connectionGuid17.m_stringLength
		          = m_stringLength24.

		        System.String connectionGuid19 = node_Min.GetConnectionGuid()
		          = connectionGuid18.

		        if ( > 1)
                    goto INSN_182E63796
                endif
		        ulong local148 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63796:
		        System.Int32 m_stringLength25 = connectionGuid18.m_stringLength
		          = m_stringLength25.

		        System.String connectionGuid20 = node_Min.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Max node_Max = new ProjectM.Sequencer.Node_Max()

		        node_Max..ctor(connectionGuid15, connectionGuid19, connectionGuid20) //(String output, String input1, String input2)
		          = connectionGuid20.

		        if ( > 0)
                    goto INSN_182E637FA
                endif
		        ulong local153 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E637FA:
		        System.Int32 m_stringLength26 = connectionGuid19.m_stringLength
		          = m_stringLength26.
		          = local153.
		          = connectionGuid20.

		        if ( > 1)
                    goto INSN_182E63832
                endif
		        ulong local155 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63832:
		        System.Int32 m_stringLength27 = connectionGuid19.m_stringLength
		          = m_stringLength27.
		          = local155.
		          = connectionGuid20.

		        if ( > 2)
                    goto INSN_182E63862
                endif
		        ulong local157 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63862:
		        System.Int32 m_stringLength28 = connectionGuid19.m_stringLength
		          = m_stringLength28.
		          = local157.
		          = connectionGuid20.

		        if ( > 3)
                    goto INSN_182E63892
                endif
		        ulong local159 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63892:
		        System.Int32 m_stringLength29 = connectionGuid19.m_stringLength
		          = m_stringLength29.
		          = local159.
		          = connectionGuid20.

		        if ( > 0)
                    goto INSN_182E638C1
                endif
		        ulong local161 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E638C1:
		        System.Int32 m_stringLength30 = connectionGuid20.m_stringLength
		          = m_stringLength30.

		        System.String connectionGuid21 = node_Max.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Split node_Split = new ProjectM.Sequencer.Node_Split()

		        node_Split..ctor()
		          = connectionGuid21.

		        if ( > 0)
                    goto INSN_182E63934
                endif
		        ulong local166 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63934:
		        System.Int32 m_stringLength31 = connectionGuid19.m_stringLength
		          = m_stringLength31.
		          = local166.
		          = connectionGuid21.

		        if ( > 1)
                    goto INSN_182E63969
                endif
		        ulong local168 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63969:
		        System.Int32 m_stringLength32 = connectionGuid19.m_stringLength
		          = m_stringLength32.
		          = local168.
		          = connectionGuid21.

		        if ( > 2)
                    goto INSN_182E6399E
                endif
		        ulong local170 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E6399E:
		        System.Int32 m_stringLength33 = connectionGuid19.m_stringLength
		          = m_stringLength33.
		          = local170.
		          = connectionGuid21.

		        if ( > 0)
                    goto INSN_182E639CE
                endif
		        ulong local172 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E639CE:
		        System.Int32 m_stringLength34 = connectionGuid19.m_stringLength
		          = m_stringLength34.

		        System.String connectionGuid22 = node_Split.GetConnectionGuid()
		          = connectionGuid21.

		        if ( > 1)
                    goto INSN_182E63A04
                endif
		        ulong local176 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63A04:
		        System.Int32 m_stringLength35 = connectionGuid19.m_stringLength
		          = m_stringLength35.

		        System.String connectionGuid23 = node_Split.GetConnectionGuid()
		          = connectionGuid21.

		        if ( > 2)
                    goto INSN_182E63A35
                endif
		        ulong local180 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63A35:
		        System.Int32 m_stringLength36 = connectionGuid19.m_stringLength
		          = m_stringLength36.

		        System.String connectionGuid24 = node_Split.GetConnectionGuid()
		          = connectionGuid21.

		        if ( > 3)
                    goto INSN_182E63A65
                endif
		        ulong local184 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_182E63A65:
		        System.Int32 m_stringLength37 = connectionGuid21.m_stringLength
		          = m_stringLength37.

		        System.String connectionGuid25 = node_Split.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Combine node_Combine = new ProjectM.Sequencer.Node_Combine()

		        node_Combine..ctor()
		          = connectionGuid25.
		          = connectionGuid25.

		        System.String connectionGuid26 = node_Combine.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Length node_Length = new ProjectM.Sequencer.Node_Length()

		        node_Length..ctor()
		          = connectionGuid26.
		        System.String _OutputName3 = node_Length._OutputName
		          = connectionGuid26.

		        System.String connectionGuid27 = node_Length.GetConnectionGuid()
		        ProjectM.Sequencer.Node_Normalize node_Normalize = new ProjectM.Sequencer.Node_Normalize()

		        node_Normalize..ctor(_OutputName3, connectionGuid27) //(String output, String input)
		          = connectionGuid27.

		        System.String connectionGuid28 = node_Normalize.GetConnectionGuid()
		          = connectionGuid27.
		        System.Int32 m_stringLength38 = connectionGuid28.m_stringLength
		        ProjectM.Sequencer.Node_DirectionToQuaternion node_DirectionToQuaternion = new ProjectM.Sequencer.Node_DirectionToQuaternion()

		        node_DirectionToQuaternion..ctor()
		          = m_stringLength38.



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	System.String GetConnectionGuid(ProjectM.Sequencer.GraphNodeInSocket inSocket)

		System.Boolean hasConnection = inSocket.HasConnection

		if (hasConnection == False)
		    System.String _Guid = inSocket._Guid
		    return _Guid
		endif
        
		return hasConnection
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	System.Void AddDefaultValue(Stunlock.Sequencer.GraphBuilder graphBuilder, Stunlock.Sequencer.BlackboardRegisterType socketType, Stunlock.Sequencer.SocketDefaultValue defaultValue, System.String socketGuid)
		System.Int32 local5 = socketType.value__
		System.Int32 local6 = local5 - 1

		if (local6 <= 12)
		     += constant14

		    System.Single float1Value = defaultValue.Float1Value
		    ProjectM.Sequencer.Node_Float node_Float = new ProjectM.Sequencer.Node_Float()

		    node_Float..ctor()

		    graphBuilder.AddNode(node_Float) //(GraphNodeBase node)
		endif
        
		return

		[instruction error - managed method being called is null]
		ProjectM.Sequencer.Node_Float2 node_Float2 = new ProjectM.Sequencer.Node_Float2()

		node_Float2..ctor()
		endwhile
    
		goto INSN_182E62897
    

		[instruction error - managed method being called is null]
		  = node_Float2.
		ProjectM.Sequencer.Node_Float3 node_Float3 = new ProjectM.Sequencer.Node_Float3()

		node_Float3..ctor()

		[instruction error - managed method being called is null]
		ProjectM.Sequencer.Node_Float4 node_Float4 = new ProjectM.Sequencer.Node_Float4()

		node_Float4..ctor()

		[instruction error - managed method being called is null]
		ProjectM.Sequencer.Node_Int node_Int = new ProjectM.Sequencer.Node_Int()

		node_Int..ctor()

		[instruction error - managed method being called is null]
		ProjectM.Sequencer.Node_Int2 node_Int2 = new ProjectM.Sequencer.Node_Int2()

		node_Int2..ctor()

		[instruction error - managed method being called is null]
		  = node_Int2.
		ProjectM.Sequencer.Node_Int3 node_Int3 = new ProjectM.Sequencer.Node_Int3()

		node_Int3..ctor()
		ProjectM.Sequencer.Node_Int4 node_Int4 = new ProjectM.Sequencer.Node_Int4()

		node_Int4..ctor()

		[instruction error - managed method being called is null]
		ProjectM.Sequencer.Node_Quaternion node_Quaternion = new ProjectM.Sequencer.Node_Quaternion()

		node_Quaternion..ctor()

		[instruction error - managed method being called is null]
		ProjectM.Sequencer.Node_Bone node_Bone = new ProjectM.Sequencer.Node_Bone()

		node_Bone..ctor()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	static System.Void LogIfRegisterIsMissing(System.Int32 register, System.String registerName, ProjectM.Sequencer.SequenceEditorObject sequenceAsset)
		System.String[] local3 = new System.String[5]

		if ("CreateSequenceSystem - Target blackboard register was missing for '" != 0)

		    if ("CreateSequenceSystem - Target blackboard register was missing for '" == 0)
                goto INSN_182E6B9A1
            endif
		endif
        
		local3[0] = "CreateSequenceSystem - Target blackboard register was missing for '"

		if (registerName == 0)
            goto INSN_182E6B831
        endif

		if ("CreateSequenceSystem - Target blackboard register was missing for '" == 0)
            goto INSN_182E6B9C1
        endif

		INSN_182E6B831:
		local3[1] = registerName

		if ("' in Sequence '" == 0)
            goto INSN_182E6B875
        endif

		if ("' in Sequence '" == 0)
            goto INSN_182E6B9E1
        endif

		INSN_182E6B875:
		local3[2] = "' in Sequence '"
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(sequenceAsset, local5) //(Object x, Object y)

		if (boolean == False)
            goto INSN_182E6B8C6
        endif

		INSN_182E6B8C6:

		System.String name = sequenceAsset.name

		if (name == 0)
            goto INSN_182E6B8F9
        endif

		if (name == 0)
            goto INSN_182E6BA01
        endif

		INSN_182E6B8F9:
		local3[3] = name

		if ("'" == 0)
            goto INSN_182E6B93D
        endif

		if ("'" == 0)
            goto INSN_182E6BA21
        endif

		INSN_182E6B93D:
		local3[4] = "'"

		System.String string = System.String.Concat(local3) //(String[] values)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_182E6B9A1:

		INSN_182E6B9C1:

		INSN_182E6B9E1:

		INSN_182E6BA01:

		INSN_182E6BA21:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.SequenceConversionSystem/CreateData> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.SequenceConversionSystem/CreateData>()

		dictionary..ctor(0x1000) //(Int32 capacity)
		this._SequencesToConvert = dictionary

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


