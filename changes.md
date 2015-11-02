 //validation
                    var validFormat = new RegExp('^[A-Za-z0-9]');
                    //console.log(validFormat.test(term) + term);
                    if(!validFormat.test(term)){
                    	$("#erroMessage").css("display","block");
                    	return;
                    	}
                    $("#erroMessage").css("display","none");


===========================

<span id="erroMessage" style="display:none;color:red">Please enter alphabet or number as the first character</span>