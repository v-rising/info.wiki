Type: FrameRecorder


	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder
	static ProjectM.FrameRecorder GetOrAdd(UnityEngine.GameObject gameObject)

		ProjectM.FrameRecorder component = gameObject.GetComponent<ProjectM.FrameRecorder>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local3) //(Object x, Object y)

		if (boolean != False)

		    ProjectM.FrameRecorder frameRecorder = gameObject.AddComponent<ProjectM.FrameRecorder>()
		    return frameRecorder
		endif
        
		return component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder
	System.Collections.IEnumerator RecordFrameInternal()
		ProjectM.FrameRecorder/<RecordFrameInternal>d__5 enumeratorInstance = new ProjectM.FrameRecorder/<RecordFrameInternal>d__5()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder
	System.Void LateUpdate()

		if (this.RecordEveryFrame != False)
		    ProjectM.FrameRecorder/<RecordFrameInternal>d__5 enumeratorInstance = new ProjectM.FrameRecorder/<RecordFrameInternal>d__5()
		    ulong local3 = 0

		    enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		    enumeratorInstance.<>4__this = this

		    UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance) //(IEnumerator routine)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder
	System.Void RecordThisFrame()
		ProjectM.FrameRecorder/<RecordFrameInternal>d__5 enumeratorInstance = new ProjectM.FrameRecorder/<RecordFrameInternal>d__5()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this

		UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance) //(IEnumerator routine)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FrameRecorder
	System.Void .ctor()

		base..ctor()
		return


