```php
<?php

/**
 * DorewSite Software
 * Author: Dorew
 * Email: khanh65me1@gmail.com or awginao@protonmail.com
 * Website: https://dorew.gq
 * License: license.txt
 * Copyright: (C) 2022 Dorew All Rights Reserved.
 * This file is part of the source code.
 */

define('_DOREW', 1);
$system_path = '';
require_once $_SERVER['DOCUMENT_ROOT'] . '/cms/core.php';

if (defined('STDIN')) {
	chdir(dirname(__FILE__));
}

if (($_temp = realpath($system_path)) !== FALSE) {
	$system_path = $_temp . DIRECTORY_SEPARATOR;
} else {
	// Ensure there's a trailing slash
	$system_path = strtr(
		rtrim($system_path, '/\\'),
		'/\\',
		DIRECTORY_SEPARATOR
	) . DIRECTORY_SEPARATOR;
}

// Is the system path correct?
if (!is_dir($system_path)) {
	header('HTTP/1.1 503 Service Unavailable.', TRUE, 503);
	echo 'Your system folder path does not appear to be set correctly. Please open the following file and correct this: ' . pathinfo(__FILE__, PATHINFO_BASENAME);
	exit(3); // EXIT_CONFIG
}

define('SELF', pathinfo(__FILE__, PATHINFO_BASENAME));

// Path to the system directory
define('BASEPATH', $system_path);
define('VIEWPATH', $dir_tpl);

// Download
if (strpos($_SERVER['REQUEST_URI'], '/download/') !== false || strpos($_SERVER['REQUEST_URI'], '/file/') !== false) {
    $path_dl = '/assets/system/upload'; // đường dẫn lưu trữ
    $dir_dl = $_SERVER['DOCUMENT_ROOT'] . $path_dl; // đường dẫn lưu trữ
    # lấy thư mục và tên file
    if (strpos($_SERVER['REQUEST_URI'], '/download') !== false) {
        $get_uri_dl = str_replace('/download', '', $_SERVER['REQUEST_URI']);
    } else {
        $get_uri_dl = str_replace('/file', '', $_SERVER['REQUEST_URI']);
    }
    $file_dl = $dir_dl . $get_uri_dl; // đường dẫn file
    if (file_exists($file_dl)) {
        $name_dl = explode('_', basename($file_dl));
        array_shift($name_dl);
        $name_dl = implode('_', $name_dl);
        $fp_dl = fopen($file_dl, 'rb');
        if (strpos($_SERVER['REQUEST_URI'], '/download/') !== false) {
            header("Content-Type: application/octet-stream");
            header("Content-Length: " . filesize($file_dl));
            header("Content-Disposition: attachment; filename=" . $name_dl);
        } else {
            # lấy đuôi file
            $img_ext = ['jpg', 'jpeg', 'png', 'gif', 'bmp', 'svg', 'webp'];
            $audio_ext = ['mp3', 'wav', 'ogg', 'wma', 'flac', 'aac', 'm4a', 'm4b', 'm4p', 'm4r', 'm4v', 'mp4', '3gp', '3g2', '3gpp', '3gpp2', 'amr', 'awb', 'wma', 'wmv', 'webm', 'mkv', 'flv', 'f4v', 'f4p', 'f4a', 'f4b'];
            $ext_dl = explode('.', $_SERVER['REQUEST_URI']);
            $ext_dl = strtolower(array_pop($ext_dl));

            # hiển thị
            if (in_array($ext_dl, $img_ext)) {
                header('Content-Type: image/' . $ext_dl);
            } elseif (in_array($ext_dl, $audio_ext)) {
                header('Content-Type: audio/' . $ext_dl);
            } else {
                header("Content-Type: application/octet-stream");
            }
            header("Content-Length: " . filesize($file_dl));
            if (in_array($ext_dl, $img_ext) || in_array($ext_dl, $audio_ext)) {
                header('Content-Disposition: inline; filename=' . $name_dl);
            } else {
                header("Content-Disposition: attachment; filename=" . $name_dl);
            }
        }
        fpassthru($fp_dl);
    } else {
        exit('File không tồn tại!');
    }
    exit();
} elseif (strpos($_SERVER['REQUEST_URI'], '/assets/system/upload/') !== false) {
    exit('File không tồn tại!');
}

require_once BASEPATH . 'libs/core.php';
require_once BASEPATH . 'libs/vendor/autoload.php';

$ext_path = explode('.', $pathTWIG);
if (count($ext_path) < 2) {
	$check_ext = 'html';
} else {
	$check_ext = array_pop($ext_path);
}
$check_ext = strtolower($check_ext);

function get_format($ext)
{
	$mime = array(
		'htm' => 'text/html',
		'html' => 'text/html',
		'php' => 'text/html',
		'twig' => 'text/html',
		'txt' => 'text/plain',
		'css' => 'text/css',
		'js' => 'application/javascript',
		'json' => 'application/json',
		'xml' => 'application/xml',
		'rss' => 'application/rss+xml',
		'png' => 'image/png',
		'jpg' => 'image/jpeg',
		'jpeg' => 'image/jpeg',
		'gif' => 'image/gif',
		'ico' => 'image/x-icon',
		'svg' => 'image/svg+xml',
		'bmp' => 'image/bmp',
		'tiff' => 'image/tiff',
		'tif' => 'image/tiff',
		'webp' => 'image/webp',
		'psd' => 'image/vnd.adobe.photoshop',
	);
	if ($mime[$ext]) {
		return $mime[$ext];
	} else {
		return 'text/html';
	}
}

header('Content-Type: ' . get_format($check_ext));

if (in_array($check_ext, $image_ext)) {
	readfile($dir_tpl . '/' . $pathTWIG);
	exit;
}

$loader = new \Twig\Loader\FilesystemLoader(VIEWPATH);
$twig = new \Twig\Environment($loader);
spl_autoload_register(function ($className) {
	$filepath = BASEPATH . "libs/dorew/" . $className . ".php";
	if (file_exists($filepath)) require_once $filepath;
});

$GET_FormURI = new FormURI();
$GET_SomeFunctions = new SomeFunctions();
$METHOD_QuerySQL = new QuerySQL();

$twig->addExtension(new BBcode());
$twig->addExtension($GET_FormURI);
$twig->addExtension($METHOD_QuerySQL);
$twig->addExtension($GET_SomeFunctions);
$twig->addExtension(new SomeFilter());
$twig->addExtension(new UploadFile());

echo $twig->render($pathTWIG, [
    'login' => $GLOBALS['METHOD_QuerySQL']->is_login(),
    'current_url' => $GLOBALS['GET_FormURI']->current_url(),
    'layout' => $GLOBALS['GET_SomeFunctions']->display_layout(),
	'dir' => ['css' => '/', 'js' => '/', 'img' => '/'],
	'api' => [
        'is_login' => $GLOBALS['METHOD_QuerySQL']->is_login(),
        'uri' => [
            'segments' => $GLOBALS['GET_FormURI']->get_uri_segments(),
            'current' => $GLOBALS['GET_FormURI']->current_url()
        ],
        'browser' => [
            'ip' => $GLOBALS['GET_SomeFunctions']->ip(),
            'user_agent' => $GLOBALS['GET_SomeFunctions']->user_agent()
        ]
   ]
]);
```