//https://www.google.com/recaptcha/admin
$reCaptcha = new ReCaptcha();
$reCaptcha->setConfig($privateGoogleKey);

 if (empty($captcha)) {
            $populateForm = array('type' => 'error', 'message' => 'É obrigatório informar o captcha, para evitar fraudes no site');
            echo json_encode($populateForm);
            die;
        }
        $responseCaptcha = $reCaptcha->verifyResponse($prospect->getIP(), $captcha);
        if ($responseCaptcha == null || !$responseCaptcha->success) {
            $populateForm = array('type' => 'error', 'message' => 'É obrigatório validar o captcha, para evitar fraudes no site');
            echo json_encode($populateForm);
            die;
        }