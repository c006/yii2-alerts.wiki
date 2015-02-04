Full example.


Controller example:

`    public function actionLogin()`
    `{`
        `if (!\Yii::$app->user->isGuest) {`
            `return $this->goHome();`
        `}`
        `$model = new LoginForm();`
        `if ($model->load(Yii::$app->request->post())) {`
            `if (!$model->login()) {`
                `Alerts::setMessage('Login failed, please try again');`
                `Alerts::setAlertType(Alerts::ALERT_DANGER);`
            `} else {`
                `Alerts::setMessage('Welcome, ' . \Yii::$app->user->username);`
                `Alerts::setAlertType(Alerts::ALERT_SUCCESS);`


                `return $this->goBack();`
            `}`
        `}`

        `return $this->render('login', [`
            `'model' => $model,`
        `]);`

    `}`




Layout (main):

`
    <div class="container">
        <?= Breadcrumbs::widget([
                                    'links' => isset($this->params['breadcrumbs']) ? $this->params['breadcrumbs'] : [],
                                ]) ?>
        <?= Alert::widget() ?>
        <?= \c006\alerts\Alerts::widget(['countdown' => '8']) ?>
        <?= $content ?>
    </div>
`
