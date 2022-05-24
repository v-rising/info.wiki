Type: ParticleEventBuilder


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleEventBuilder
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, ProjectM.Sequencer.SequenceEditorObject sequenceEditorObject)
		ulong local5 = 0
		System.Int32 96 = 96

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		System.Collections.Generic.List`1<ProjectM.Sequencer.LineRendererBuilder> lineRenderers = this.LineRenderers
		ulong local13 = 0

		if (local13 < )
		    ulong local14 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = lineRenderers._items
		    ulong local16 = 0
		    T t = _items[local13]

		    Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		    System.Collections.Generic.List`1<ProjectM.Sequencer.LineRendererBuilder> lineRenderers2 = this.LineRenderers

		    lineRenderers2.set_Item(local13, local16) //(Int32 index, T value)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.LineRendererBuilder> lineRenderers3 = this.LineRenderers
		    local13 += 1
		    local13 += 32

		    if (lineRenderers3 == 0)
		    endwhile
            
		    goto INSN_184B64CD6
            
		else
		    System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectBuilder> visualEffectParameters = this.VisualEffectParameters

		    while (local13 < )
		        ulong local21 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = visualEffectParameters._items
		        ulong local23 = 0
		        T t2 = _items2[local13]

		        Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		        System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectBuilder> visualEffectParameters2 = this.VisualEffectParameters

		        visualEffectParameters2.set_Item(local13, local23) //(Int32 index, T value)
		        System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectBuilder> visualEffectParameters3 = this.VisualEffectParameters
		        local13 += 1
		        local13 += 96
		    endwhile
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleEventBuilder
	Stunlock.Sequencer.NodeTypeEnum GetNodeType()
		return 5



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleEventBuilder
	System.String GetDebugName()
		UnityEngine.GameObject prefab = this.Prefab

		System.String name = prefab.name

		System.String string = System.String.Concat("Particle (", name, ")") //(String str0, String str1, String str2)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleEventBuilder
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectBuilder> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.VisualEffectBuilder>()

		list..ctor()
		this.VisualEffectParameters = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.LineRendererBuilder> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.LineRendererBuilder>()

		list2..ctor()
		this.LineRenderers = list2

		base.OnCreateForCompiler()
		return


