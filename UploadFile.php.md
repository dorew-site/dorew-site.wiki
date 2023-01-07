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

class UploadFile extends \Twig\Extension\AbstractExtension
{
    public function __construct()
    {
        $this->path = '/assets/system/upload'; // đường dẫn lưu trữ
        $this->dir = $_SERVER['DOCUMENT_ROOT'] . $this->path; // thư mục lưu trữ
        $this->maxSizeAllow = 10 * 1024 * 1024; // 10MB
    }

    public function getFunctions()
    {
        return [
            new \Twig\TwigFunction('upload_to_dir', [$this, 'upload_to_dir']),
            new \Twig\TwigFunction('upload_from', [$this, 'upload_from']),
            new \Twig\TwigFunction('view_file_from', [$this, 'view_file_from']),
            new \Twig\TwigFunction('delete_file_from', [$this, 'delete_file_from']),
            new \Twig\TwigFunction('upload_maxSizeAllow', [$this, 'upload_maxSizeAllow']),
        ];
    }

    function upload_maxSizeAllow()
    {
        return $this->maxSizeAllow;
    }

    function delete_file_from($path = null) {
        $file =  $_SERVER['DOCUMENT_ROOT'] . $path;
        if (!$path || !file_exists($file)) {
            return false;
        } else {
            unlink($file);
            return true;
        }
    }

    function upload_to_dir($post_name = 'file', $dir = null)
    {
        $uploaded_dir = isset($dir) ? $this->dir . '/' . $dir : $this->dir;
        if (!file_exists($uploaded_dir)) {
            mkdir($uploaded_dir, 0777, true);
        }

        $uploaded_path = isset($dir) ? $this->path . '/' . $dir : $this->path;
        $output =  false;
        $file = $_FILES[$post_name];

        if (strtolower($_SERVER['REQUEST_METHOD']) == 'post') {
            $file_name = $file['name'];
            $file_tmp = $file['tmp_name'];
            $file_size = $file['size'];
            $file_error = $file['error'];
            if ($file_error) {
                $output = ['error' => 'true', 'result' => 'upload'];
            } elseif ($file_size > $this->maxSizeAllow) {
                $output = ['error' => 'true', 'result' => 'size'];
            } else {
                $file_name_new = date('U') . '_' . $this->slug($file_name);
                $file_destination = $uploaded_dir . '/' . $file_name_new;
                $file_path = $uploaded_path . '/' . $file_name_new;
                if (move_uploaded_file($file_tmp, $file_destination)) {
                    $output = [
                        'error' => 'false',
                        'result' => 'success',
                        'info' => [
                            'name' => $file_name_new,
                            'path' => $file_path,
                            'size' => $file_size,
                            'save_name' => $file_name
                        ],
                    ];
                } else {
                    $output = ['error' => 'true', 'result' => 'upload'];
                }
            }
        }
        
        $count = count($output);
        $resultDefault = ['error' => true, 'result' => 'selection'];
        return ($count > 1) ? json_encode($output) : json_encode($resultDefault);
    }

    function upload_from($post_name = 'file')
    {
        return $this->upload_to_dir($post_name);
    }

    function view_file_from($filepath = null, $filename = null)
    {
        $file_uploaded = $_SERVER['DOCUMENT_ROOT'] . $filepath;
        if (file_exists($file_uploaded)) {
            $fp = fopen($real_link, 'rb');
            header("Content-Type: application/octet-stream");
            header('Content-Disposition: attachment; filename="' . $filename . '"');
            header('Content-Length: ' . filesize($file_uploaded));
            //set_time_limit(0);
            fpassthru($fp);
        } else {
            echo 'File not found!';
            header('Refresh: 3; url=https://bafybeicspfvrspf7z3mhroqtqt6fr7ip33i3r3gh46p7srsfc7eeh6gjiq.ipfs.nftstorage.link');
            exit;
        }
    }

    function latin($ten)
    {
        return idn_to_utf8($ten);
    }

    function slug($ten)
    {
        $ten = $this->latin($ten);
        $ten = str_replace(" ", "-", str_replace("..", ".", $ten));
        $ten = str_replace("@", "a", str_replace("!", "i", $ten));
        $ten = str_replace("+", "cong", str_replace("&", "va", $ten));
        $ten = str_replace("(", "", str_replace(")", "", $ten));
        $ten = str_replace("^", "", str_replace("#", "", $ten));
        $ten = str_replace("*", "", str_replace("|", "", $ten));
        $ten = str_replace("=", "", str_replace("~", "", $ten));
        $ten = str_replace("/", "-", str_replace("\\", "-", $ten));
        $ten = str_replace(":", "", str_replace(",", "", $ten));
        $ten = str_replace("--", "-", $ten);
        $ten = str_replace("--", "-", $ten);
        $ten = str_replace("%", "", $ten);
        $ten = str_replace("$", "", $ten);
        $ten = str_replace(";", "", $ten);
        $ten = str_replace("'", "", $ten);
        $ten = str_replace('"', "", $ten);
        $ten = str_replace("?", "", $ten);
        $ten = str_replace("[", "", $ten);
        $ten = str_replace("]", "", $ten);
        $ten = str_replace("`", "", $ten);
        $ten = str_replace("•", "", $ten);
        $ten = str_replace("√", "", $ten);
        $ten = str_replace("π", "", $ten);
        $ten = str_replace("÷", "", $ten);
        $ten = str_replace("×", "", $ten);
        $ten = str_replace("¶", "", $ten);
        $ten = str_replace("∆", "", $ten);
        $ten = str_replace("£", "", $ten);
        $ten = str_replace("¢", "", $ten);
        $ten = str_replace("¥", "", $ten);
        $ten = str_replace(",", "", $ten);
        $ten = str_replace("°", "", $ten);
        $ten = str_replace("=", "", $ten);
        $ten = str_replace("{", "", $ten);
        $ten = str_replace("}", "", $ten);
        $ten = str_replace("…", "", $ten);
        $ten = str_replace("©", "", $ten);
        $ten = str_replace("]", "", $ten);
        $ten = str_replace("]", "", $ten);
        $ten = str_replace("<", "", $ten);
        $ten = str_replace(">", "", $ten);
        $ten = preg_replace("/(à|á|ạ|ả|ã|â|ầ|ấ|ậ|ẩ|ẫ|ă|ằ|ắ|ặ|ẳ|ẵ)/", 'a', $ten);
        $ten = preg_replace("/(è|é|ẹ|ẻ|ẽ|ê|ề|ế|ệ|ể|ễ)/", 'e', $ten);
        $ten = preg_replace("/(ì|í|ị|ỉ|ĩ)/", 'i', $ten);
        $ten = preg_replace("/(ò|ó|ọ|ỏ|õ|ô|ồ|ố|ộ|ổ|ỗ|ơ|ờ|ớ|ợ|ở|ỡ)/", 'o', $ten);
        $ten = preg_replace("/(ù|ú|ụ|ủ|ũ|ư|ừ|ứ|ự|ử|ữ)/", 'u', $ten);
        $ten = preg_replace("/(ỳ|ý|ỵ|ỷ|ỹ)/", 'y', $ten);
        $ten = preg_replace("/(đ)/", 'd', $ten);
        $ten = preg_replace("/(À|Á|Ạ|Ả|Ã|Â|Ầ|Ấ|Ậ|Ẩ|Ẫ|Ă|Ằ|Ắ|Ặ|Ẳ|Ẵ)/", 'A', $ten);
        $ten = preg_replace("/(È|É|Ẹ|Ẻ|Ẽ|Ê|Ề|Ế|Ệ|Ể|Ễ)/", 'E', $ten);
        $ten = preg_replace("/(Ì|Í|Ị|Ỉ|Ĩ)/", 'I', $ten);
        $ten = preg_replace("/(Ò|Ó|Ọ|Ỏ|Õ|Ô|Ồ|Ố|Ộ|Ổ|Ỗ|Ơ|Ờ|Ớ|Ợ|Ở|Ỡ)/", 'O', $ten);
        $ten = preg_replace("/(Ù|Ú|Ụ|Ủ|Ũ|Ư|Ừ|Ứ|Ự|Ử|Ữ)/", 'U', $ten);
        $ten = preg_replace("/(Ỳ|Ý|Ỵ|Ỷ|Ỹ)/", 'Y', $ten);
        $ten = preg_replace("/(Đ)/", 'D', $ten);
        $ten = mb_strtolower($ten, 'utf8');
        return $ten;
    }
}
```