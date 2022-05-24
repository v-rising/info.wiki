Type: SmoothParameter_Behaviour


	Generated Pseudocode:

	Declaring Type: SmoothParameter_Behaviour
	System.Void OnStateUpdate(UnityEngine.Animator animator, UnityEngine.AnimatorStateInfo stateInfo, System.Int32 layerIndex)
		System.String inputParameter = this.InputParameter

		System.Single float = animator.GetFloat(inputParameter) //(String name)
		System.Single _LastValue = this._LastValue
		ulong local8 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		System.Single speed = this.Speed
		deltaTime = _LastValue

		System.Single single = UnityEngine.Mathf.MoveTowards(deltaTime, float, speed) //(Single current, Single target, Single maxDelta)
		System.String outputParameter = this.OutputParameter
		speed = single
		_LastValue = single

		animator.SetFloat(outputParameter, speed) //(String name, Single value)
		this._LastValue = _LastValue
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SmoothParameter_Behaviour
	System.Void .ctor()

		base..ctor()
		return


