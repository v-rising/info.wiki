Type: RandomAnimatorFloat


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomAnimatorFloat
	System.Void Awake()

		UnityEngine.Animator component = base.GetComponent<UnityEngine.Animator>()
		this._Animator = component



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomAnimatorFloat
	System.Void Update()
		ulong local1 = 0

		if (local1 != this._Time)
		    UnityEngine.Animator _Animator = this._Animator
		    System.Int32 layer = this.Layer

		    System.Single layerWeight = _Animator.GetLayerWeight(layer) //(Int32 layerIndex)
		    System.Single layerWeightThreshold = this.LayerWeightThreshold
		endif
        
		UnityEngine.Animator _Animator2 = this._Animator
		  = .

		System.Single single = UnityEngine.Random.Range()

		_Animator2.SetFloatID()
		System.Single frequency = this.Frequency
		this._Time = frequency
		ulong local15 = 0
		System.Single _Time = this._Time

		System.Single deltaTime = UnityEngine.Time.deltaTime
		this._Time = _Time
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomAnimatorFloat
	System.Void .ctor()
		this.Layer = 2
		this.LayerWeightThreshold = 0.05

		base..ctor()
		return


