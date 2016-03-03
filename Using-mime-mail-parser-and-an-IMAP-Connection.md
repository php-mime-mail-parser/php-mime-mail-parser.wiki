For those wondering how to link up your IMAP connection to this mail parser, I have one possible solution. I hope the code below helps those that are trying to figure that out. Sorry about the formatting, was having trouble making it work.

`    function getdata($host, $login, $password, $savedirpath, $deleteMail = false)`
    `{`
        `$savedirpath = str_replace('\\', '/', $savedirpath);`
        
    `if (substr($savedirpath, strlen($savedirpath) - 1) != '/') {`
            `$savedirpath .= '/';`
        `}`

        `$mbox = imap_open($host, $login, $password) or die("connection errror: " . imap_last_error());`
        `for ($msgNumber = 1; $msgNumber <= imap_num_msg($mbox); $msgNumber++) {`

            `$imap_body = imap_fetchheader($mbox, $msgNumber) . imap_body($mbox, $msgNumber);`

            `$Parser = new PhpMimeMailParser\Parser();`
            `$Parser->setText($imap_body);`


            `// We can get all the necessary data`
            `$msgTo = $Parser->getHeader('to');`
            `$msgFrom = $Parser->getHeader('from');`
            `$msgSubject = $Parser->getHeader('subject');`
            `$msgId = $Parser->getHeader('message-id');`
            `$msgInfo = $Parser->getHeaders();`


            `echo PHP_EOL . "*** $msgTo : $msgFrom : $msgSubject : $savedirpath" . PHP_EOL;`
            `echo PHP_EOL . "**********************************" . PHP_EOL;`

            `$Parser->saveAttachments($savedirpath);`
            `$attachments = $Parser->getAttachments();`
            `$saveFiles = array();`

            `if (count($attachments) > 0) {`
                `foreach ($attachments as $attachment) {`
                    `echo 'Filename : ' . $attachment->getFilename() . PHP_EOL; // logo.jpg`
                    `echo 'Filesize : ' . filesize($savedirpath . $attachment->getFilename()) . PHP_EOL; // 1000`
                    `echo 'Filetype : ' . $attachment->getContentType() . PHP_EOL; // image/jpeg`
                    `$saveFiles[] = $savedirpath . $attachment->getFilename();`
                `}`
            `}`

            `if ($deleteMail === true) {`
                `imap_delete($mbox, $msgNumber);`
            `}`
        `}`
        `if ($deleteMail === true) {`
            `imap_expunge($mbox);`
        `}`
        `imap_close($mbox);`
    `}`
