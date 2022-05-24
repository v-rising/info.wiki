Type: Sequence_Editor_LineRendererParameter


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Sequence_Editor_LineRendererParameter
	System.Void ValidatePositions(HybridLineRendererComponent lineRenderer)
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter/DummyPositionValue> positions = this.Positions

		if (positions == 0)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter/DummyPositionValue> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter/DummyPositionValue>()

		    list..ctor()
		    this.Positions = list
		    System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter/DummyPositionValue> positions2 = this.Positions
		endif
        
		System.Int32 _size = positions._size
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions3 = lineRenderer.Positions
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter/DummyPositionValue> positions4 = this.Positions

		if (_size >= )
            goto INSN_1847F4B87
        endif
		ulong local8 = 0

		positions4.Add(local8) //(T item)
		_size += 1

		INSN_1847F4B87:
		System.Int32 _size2 = positions4._size
		System.Collections.Generic.List`1<UnityEngine.Vector3> positions5 = lineRenderer.Positions
		System.Collections.Generic.List`1<ProjectM.Sequencer.Sequence_Editor_LineRendererParameter/DummyPositionValue> positions6 = this.Positions

		positions6.RemoveAt(_size2) //(Int32 index)
		return
		throw new System.NullReferenceException()


