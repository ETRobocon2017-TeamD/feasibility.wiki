ev3devのpython EV3ライブラリにて モーターrunコマンドにかかる時間を計測した。
再現コードは以下のGist

[Etanoke/gist:2b000e077c7145cf3ea3cd6116ca5c9f](https://gist.github.com/Etanoke/2b000e077c7145cf3ea3cd6116ca5c9f)

コマンドは以下

> python3 -m cProfile -s cumulative timer_test.py

結果は以下

<pre>
         11750 function calls (11581 primitive calls) in 4.931 seconds

   Ordered by: cumulative time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
     18/1    0.136    0.008    4.932    4.932 {built-in method exec}
        1    0.189    0.189    4.932    4.932 timer_test.py:2(<module>)
</pre>

@m_tanaka さっきのcProfileを累積時間でなくて内部時間でソートした全内容です

<pre>
         11750 function calls (11581 primitive calls) in 4.859 seconds

   Ordered by: internal time

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
      101    0.528    0.005    0.528    0.005 {built-in method print}
    99/96    0.340    0.003    1.105    0.012 {built-in method __build_class__}
       15    0.310    0.021    0.310    0.021 {built-in method loads}
       53    0.203    0.004    0.653    0.012 <frozen importlib._bootstrap>:2016(find_spec)
        1    0.175    0.175    4.860    4.860 timer_test.py:2(<module>)
     18/1    0.137    0.008    4.861    4.861 {built-in method exec}
      200    0.136    0.001    0.136    0.001 {built-in method now}
      325    0.120    0.000    0.163    0.001 <frozen importlib._bootstrap>:52(<listcomp>)
      201    0.108    0.001    0.266    0.001 core.py:199(_set_attribute)
      325    0.108    0.000    0.292    0.001 <frozen importlib._bootstrap>:50(_path_join)
     12/8    0.097    0.008    0.297    0.037 sre_parse.py:441(_parse)
      204    0.083    0.000    0.097    0.000 sre_parse.py:195(__next)
      102    0.067    0.001    0.067    0.001 {built-in method stat}
      201    0.057    0.000    0.057    0.000 {method 'write' of '_io.FileIO' objects}
        2    0.052    0.026    0.052    0.026 {built-in method load_dynamic}
       82    0.051    0.001    0.056    0.001 re.py:235(escape)
      330    0.045    0.000    0.045    0.000 <frozen importlib._bootstrap>:518(_verbose_message)
        6    0.044    0.007    0.044    0.007 {built-in method init_builtin}
      397    0.044    0.000    0.044    0.000 {built-in method getattr}
      680    0.043    0.000    0.043    0.000 {method 'rstrip' of 'str' objects}
      303    0.043    0.000    0.043    0.000 {method 'format' of 'str' objects}
       11    0.042    0.004    0.127    0.012 abc.py:132(__new__)
      100    0.041    0.000    0.435    0.004 core.py:789(run_forever)
     21/8    0.040    0.002    0.093    0.012 sre_compile.py:33(_compile)
      201    0.039    0.000    0.039    0.000 {method 'flush' of '_io._IOBase' objects}
       23    0.039    0.002    0.822    0.036 <frozen importlib._bootstrap>:2147(_find_spec)
      100    0.038    0.000    0.172    0.002 core.py:216(set_attr_int)
      199    0.038    0.000    0.038    0.000 {method 'seek' of '_io.FileIO' objects}
      170    0.036    0.000    0.036    0.000 {built-in method hasattr}
      522    0.032    0.000    0.032    0.000 {built-in method isinstance}
       17    0.031    0.002    0.729    0.043 <frozen importlib._bootstrap>:1902(_get_spec)
      465    0.030    0.000    0.041    0.000 {method 'join' of 'str' objects}
       15    0.030    0.002    0.046    0.003 <frozen importlib._bootstrap>:1621(get_data)
        5    0.029    0.006    0.085    0.017 fnmatch.py:74(translate)
       15    0.029    0.002    0.037    0.002 <frozen importlib._bootstrap>:599(_validate_bytecode_header)
       15    0.029    0.002    0.491    0.033 <frozen importlib._bootstrap>:1534(get_code)
      101    0.028    0.000    0.177    0.002 core.py:376(command)
      182    0.028    0.000    0.114    0.001 sre_parse.py:220(get)
       15    0.027    0.002    0.095    0.006 <frozen importlib._bootstrap>:1019(init_module_attrs)
     23/2    0.026    0.001    3.519    1.760 <frozen importlib._bootstrap>:2234(_find_and_load)
        9    0.025    0.003    0.042    0.005 datetime.py:302(__new__)
        2    0.025    0.012    0.397    0.199 __init__.py:1(<module>)
        8    0.025    0.003    0.065    0.008 sre_compile.py:341(_compile_info)
      717    0.025    0.000    0.025    0.000 {method 'append' of 'list' objects}
      100    0.024    0.000    0.196    0.002 core.py:581(speed_sp)
      108    0.023    0.000    0.219    0.002 {built-in method setattr}
       30    0.023    0.001    0.023    0.001 {built-in method __new__ of type object at 0x36bdc0}
     23/2    0.022    0.001    3.510    1.755 <frozen importlib._bootstrap>:2207(_find_and_load_unlocked)
    29/16    0.022    0.001    0.028    0.002 sre_parse.py:152(getwidth)
     23/3    0.022    0.001    3.323    1.108 <frozen importlib._bootstrap>:1186(_load_unlocked)
       30    0.021    0.001    0.069    0.002 <frozen importlib._bootstrap>:437(cache_from_source)
  719/710    0.020    0.000    0.023    0.000 {built-in method len}
       95    0.019    0.000    0.080    0.001 <frozen importlib._bootstrap>:68(_path_stat)
       34    0.018    0.001    0.018    0.001 _weakrefset.py:36(__init__)
       24    0.018    0.001    0.019    0.001 <frozen importlib._bootstrap>:192(acquire)
      201    0.018    0.000    0.018    0.000 {method 'encode' of 'str' objects}
       24    0.017    0.001    0.028    0.001 <frozen importlib._bootstrap>:274(_get_module_lock)
       17    0.017    0.001    0.017    0.001 {method 'read' of '_io.FileIO' objects}
       11    0.017    0.002    0.032    0.003 abc.py:135(<setcomp>)
        1    0.016    0.016    0.412    0.412 tokenize.py:21(<module>)
      101    0.016    0.000    0.149    0.001 core.py:222(set_attr_string)
       18    0.016    0.001    0.023    0.001 functools.py:342(_make_key)
        2    0.016    0.008    0.235    0.117 __init__.py:297(namedtuple)
        1    0.016    0.016    0.153    0.153 datetime.py:5(<module>)
       53    0.015    0.000    0.033    0.001 <frozen importlib._bootstrap>:1870(_path_importer_cache)
       18    0.015    0.001    0.419    0.023 functools.py:441(wrapper)
       42    0.015    0.000    0.015    0.000 {method 'setter' of 'property' objects}
        7    0.014    0.002    0.014    0.002 {built-in method listdir}
      113    0.014    0.000    0.020    0.000 sre_parse.py:150(append)
       24    0.014    0.001    0.015    0.001 <frozen importlib._bootstrap>:217(release)
        1    0.013    0.013    2.431    2.431 core.py:33(<module>)
       15    0.013    0.001    0.326    0.022 <frozen importlib._bootstrap>:654(_compile_bytecode)
       61    0.013    0.000    0.021    0.000 sre_parse.py:142(__getitem__)
        8    0.013    0.002    0.528    0.066 re.py:273(_compile)
        7    0.012    0.002    0.023    0.003 sre_compile.py:201(_optimize_charset)
       23    0.012    0.001    0.061    0.003 <frozen importlib._bootstrap>:261(__enter__)
        8    0.012    0.001    0.012    0.001 sre_parse.py:67(__init__)
       14    0.011    0.001    0.020    0.001 __init__.py:142(_check_size)
       18    0.011    0.001    0.015    0.001 sre_parse.py:307(_escape)
       17    0.011    0.001    0.014    0.001 <frozen importlib._bootstrap>:884(spec_from_file_location)
       58    0.010    0.000    0.025    0.000 <frozen importlib._bootstrap>:2264(_handle_fromlist)
     11/8    0.010    0.001    0.303    0.038 sre_parse.py:363(_parse_sub)
       80    0.010    0.000    0.017    0.000 sre_parse.py:214(match)
       30    0.010    0.000    0.049    0.002 <frozen importlib._bootstrap>:824(cached)
       18    0.010    0.001    0.447    0.025 fnmatch.py:19(fnmatch)
       57    0.010    0.000    0.014    0.000 <frozen importlib._bootstrap>:2120(__enter__)
       57    0.010    0.000    0.012    0.000 <frozen importlib._bootstrap>:2124(__exit__)
        8    0.010    0.001    0.337    0.042 sre_parse.py:750(parse)
       15    0.009    0.001    0.115    0.008 <frozen importlib._bootstrap>:1099(create)
       15    0.009    0.001    0.016    0.001 <frozen importlib._bootstrap>:739(__exit__)
        1    0.009    0.009    0.017    0.017 token.py:71(<dictcomp>)
       23    0.009    0.000    0.011    0.000 <frozen importlib._bootstrap>:172(__init__)
        1    0.009    0.009    0.732    0.732 threading.py:1(<module>)
       10    0.009    0.001    0.485    0.049 core.py:67(list_device_names)
        8    0.009    0.001    0.513    0.064 sre_compile.py:460(compile)
       17    0.009    0.001    0.026    0.002 <frozen importlib._bootstrap>:2011(_get_spec)
       72    0.008    0.000    0.009    0.000 {method 'get' of 'dict' objects}
        1    0.008    0.008    0.018    0.018 __init__.py:266(_reset_cache)
        1    0.008    0.008    0.008    0.008 core.py:2942(FixScreenInfo)
       32    0.008    0.000    0.012    0.000 <frozen importlib._bootstrap>:56(_path_split)
       27    0.008    0.000    0.036    0.001 <frozen importlib._bootstrap>:78(_path_is_mode_type)
        2    0.008    0.004    0.010    0.005 core.py:87(matches)
        1    0.008    0.008    1.176    1.176 subprocess.py:345(<module>)
       27    0.008    0.000    0.008    0.000 sre_parse.py:138(__len__)
        3    0.007    0.002    0.016    0.005 abc.py:194(__subclasscheck__)
     15/3    0.007    0.000    3.288    1.096 <frozen importlib._bootstrap>:1465(exec_module)
        6    0.007    0.001    0.059    0.010 <frozen importlib._bootstrap>:1287(load_module)
       23    0.007    0.000    0.019    0.001 <frozen importlib._bootstrap>:1266(find_spec)
       18    0.007    0.000    0.429    0.024 fnmatch.py:64(fnmatchcase)
        4    0.007    0.002    0.007    0.002 sre_compile.py:320(_generate_overlap_table)
       84    0.007    0.000    0.007    0.000 {method 'startswith' of 'str' objects}
      126    0.006    0.000    0.006    0.000 {method 'rpartition' of 'str' objects}
        1    0.006    0.006    0.009    0.009 core.py:268(Motor)
        3    0.006    0.002    0.018    0.006 __init__.py:479(PYFUNCTYPE)
       15    0.006    0.000    0.006    0.000 <frozen importlib._bootstrap>:129(_new_module)
       81    0.006    0.000    0.006    0.000 {built-in method release_lock}
       98    0.006    0.000    0.006    0.000 {built-in method ord}
       44    0.006    0.000    0.006    0.000 {built-in method min}
       15    0.006    0.000    0.006    0.000 <frozen importlib._bootstrap>:728(__init__)
        1    0.006    0.006    0.006    0.006 timer_test.py:22(<listcomp>)
        8    0.005    0.001    0.130    0.016 <frozen importlib._bootstrap>:1156(_load_backward_compatible)
       23    0.005    0.000    0.005    0.000 {method 'match' of '_sre.SRE_Pattern' objects}
        5    0.005    0.001    0.508    0.102 core.py:117(__init__)
        2    0.005    0.003    0.005    0.003 {built-in method POINTER}
       26    0.005    0.000    0.011    0.000 {built-in method any}
        7    0.005    0.001    0.029    0.004 sre_compile.py:172(_compile_charset)
       28    0.005    0.000    0.005    0.000 {built-in method getcwd}
       30    0.005    0.000    0.007    0.000 <frozen importlib._bootstrap>:45(_r_long)
        9    0.005    0.001    0.005    0.001 {built-in method round}
       23    0.005    0.000    0.005    0.000 <frozen importlib._bootstrap>:790(__init__)
        1    0.005    0.005    0.017    0.017 _endian.py:1(<module>)
       23    0.005    0.000    0.018    0.001 <frozen importlib._bootstrap>:268(__exit__)
     15/3    0.005    0.000    3.289    1.096 <frozen importlib._bootstrap>:1122(_exec)
        8    0.005    0.001    0.162    0.020 sre_compile.py:445(_code)
        1    0.005    0.005    3.045    3.045 ev3.py:27(<module>)
        1    0.005    0.005    0.005    0.005 core.py:1317(ServoMotor)
       21    0.005    0.000    0.005    0.000 sre_parse.py:90(__init__)
        1    0.005    0.005    0.214    0.214 selectors.py:5(<module>)
       46    0.004    0.000    0.004    0.000 abc.py:9(abstractmethod)
        2    0.004    0.002    0.008    0.004 <frozen importlib._bootstrap>:2061(_fill_cache)
       36    0.004    0.000    0.009    0.000 posixpath.py:49(normcase)
        6    0.004    0.001    0.010    0.002 <frozen importlib._bootstrap>:859(spec_from_loader)
        8    0.004    0.001    0.008    0.001 sre_parse.py:190(__init__)
       17    0.004    0.000    0.733    0.043 <frozen importlib._bootstrap>:1934(find_spec)
       15    0.004    0.000    0.004    0.000 <frozen importlib._bootstrap>:732(__enter__)
     24/3    0.004    0.000    3.328    1.109 <frozen importlib._bootstrap>:313(_call_with_frames_removed)
       18    0.004    0.000    0.004    0.000 {built-in method calcsize}
       15    0.004    0.000    0.016    0.001 <frozen importlib._bootstrap>:1631(path_stats)
        5    0.004    0.001    0.008    0.002 posixpath.py:318(normpath)
        1    0.004    0.004    0.005    0.005 numbers.py:152(Real)
        1    0.004    0.004    0.013    0.013 core.py:1039(DcMotor)
       57    0.004    0.000    0.004    0.000 {built-in method acquire_lock}
        2    0.004    0.002    0.063    0.031 <frozen importlib._bootstrap>:1708(load_module)
        5    0.004    0.001    0.374    0.075 fnmatch.py:38(_compile_pattern)
        1    0.004    0.004    0.004    0.004 core.py:1539(Sensor)
       18    0.004    0.000    0.005    0.000 {method 'extend' of 'list' objects}
       18    0.004    0.000    0.005    0.000 functools.py:335(__init__)
        8    0.004    0.000    0.006    0.001 sre_compile.py:315(_simple)
        2    0.004    0.002    0.006    0.003 core.py:173(_attribute_file_open)
        1    0.003    0.003    0.005    0.005 functools.py:43(update_wrapper)
       23    0.003    0.000    0.003    0.000 <frozen importlib._bootstrap>:1000(__init__)
        3    0.003    0.001    0.003    0.001 sre_compile.py:304(<listcomp>)
       23    0.003    0.000    0.003    0.000 <frozen importlib._bootstrap>:257(__init__)
       25    0.003    0.000    0.037    0.001 <frozen importlib._bootstrap>:87(_path_isfile)
        2    0.003    0.002    0.013    0.007 <frozen importlib._bootstrap>:1853(_path_hooks)
       17    0.003    0.000    0.005    0.000 <frozen importlib._bootstrap>:1336(find_spec)
        1    0.003    0.003    0.003    0.003 core.py:2165(SoundSensor)
        4    0.003    0.001    0.456    0.114 core.py:2273(__init__)
       12    0.003    0.000    0.063    0.005 <frozen importlib._bootstrap>:546(_requires_builtin_wrapper)
        8    0.003    0.000    0.003    0.000 {built-in method compile}
       17    0.003    0.000    0.067    0.004 <frozen importlib._bootstrap>:534(_check_name_wrapper)
        1    0.003    0.003    0.513    0.513 linecache.py:6(<module>)
       76    0.003    0.000    0.003    0.000 {method 'add' of 'set' objects}
       60    0.003    0.000    0.003    0.000 <frozen importlib._bootstrap>:742(<genexpr>)
        3    0.003    0.001    0.007    0.002 _weakrefset.py:58(__iter__)
        1    0.003    0.003    0.003    0.003 <string>:5(SelectorKey)
        1    0.003    0.003    0.594    0.594 traceback.py:1(<module>)
       36    0.003    0.000    0.003    0.000 functools.py:363(<genexpr>)
       81    0.003    0.000    0.003    0.000 {built-in method abs}
        1    0.003    0.003    0.004    0.004 numbers.py:299(Integral)
       11    0.003    0.000    0.004    0.000 __init__.py:360(<genexpr>)
        1    0.003    0.003    0.005    0.005 numbers.py:32(Complex)
        1    0.003    0.003    0.061    0.061 <string>:1(<module>)
        1    0.003    0.003    0.113    0.113 numbers.py:6(<module>)
        5    0.003    0.001    0.013    0.003 core.py:102(<listcomp>)
       53    0.003    0.000    0.003    0.000 <frozen importlib._bootstrap>:34(_relax_case)
        2    0.003    0.001    0.007    0.003 <frozen importlib._bootstrap>:1979(__init__)
        3    0.003    0.001    0.015    0.005 __init__.py:73(CFUNCTYPE)
       32    0.003    0.000    0.003    0.000 <frozen importlib._bootstrap>:148(<genexpr>)
        1    0.003    0.003    0.005    0.005 <frozen importlib._bootstrap>:293(_lock_unlock_module)
        5    0.002    0.000    0.005    0.001 core.py:145(get_index)
       49    0.002    0.000    0.002    0.000 {built-in method get_ident}
       30    0.002    0.000    0.002    0.000 {built-in method from_bytes}
        1    0.002    0.002    0.002    0.002 datetime.py:616(date)
        3    0.002    0.001    0.006    0.002 sre_compile.py:302(_mk_bitmap)
        1    0.002    0.002    0.032    0.032 core.py:2908(FbMem)
        5    0.002    0.000    0.006    0.001 genericpath.py:39(isdir)
       19    0.002    0.000    0.003    0.000 tokenize.py:110(group)
       15    0.002    0.000    0.003    0.000 <frozen importlib._bootstrap>:842(parent)
       48    0.002    0.000    0.002    0.000 {built-in method allocate_lock}
       11    0.002    0.000    0.006    0.001 __init__.py:362(<genexpr>)
        1    0.002    0.002    0.003    0.003 core.py:2775(LegoPort)
       29    0.002    0.000    0.002    0.000 {method 'find' of 'bytearray' objects}
        8    0.002    0.000    0.006    0.001 <frozen importlib._bootstrap>:147(__exit__)
       45    0.002    0.000    0.002    0.000 {built-in method divmod}
        1    0.002    0.002    0.003    0.003 core.py:2262(Led)
        3    0.002    0.001    0.002    0.001 __init__.py:480(CFunctionType)
       16    0.002    0.000    0.003    0.000 sre_compile.py:442(isstring)
        1    0.002    0.002    0.002    0.002 <string>:5(TokenInfo)
       20    0.002    0.000    0.002    0.000 {built-in method is_builtin}
       30    0.002    0.000    0.002    0.000 {method 'partition' of 'str' objects}
        1    0.002    0.002    0.003    0.003 threading.py:742(Thread)
       17    0.002    0.000    0.002    0.000 {built-in method is_frozen}
        1    0.002    0.002    0.002    0.002 core.py:3052(Screen)
        5    0.002    0.000    0.012    0.002 posixpath.py:355(abspath)
        1    0.002    0.002    0.002    0.002 datetime.py:1290(datetime)
        7    0.002    0.000    0.002    0.000 _weakrefset.py:81(add)
       15    0.002    0.000    0.002    0.000 <frozen importlib._bootstrap>:1591(__init__)
        1    0.002    0.002    0.057    0.057 core.py:285(__init__)
        1    0.002    0.002    0.002    0.002 threading.py:570(Barrier)
        1    0.002    0.002    0.002    0.002 ev3.py:105(Button)
        1    0.002    0.002    0.458    0.458 ev3.py:43(Leds)
        8    0.002    0.000    0.002    0.000 sre_parse.py:265(_class_escape)
        1    0.002    0.002    0.056    0.056 core.py:108(Device)
        1    0.002    0.002    0.010    0.010 datetime.py:1808(timezone)
       22    0.002    0.000    0.002    0.000 {built-in method chr}
        3    0.002    0.001    0.019    0.006 abc.py:151(register)
        1    0.002    0.002    0.002    0.002 core.py:2581(RemoteControl)
       15    0.002    0.000    0.002    0.000 <frozen importlib._bootstrap>:850(has_location)
        1    0.002    0.002    0.004    0.004 threading.py:761(__init__)
        8    0.002    0.000    0.002    0.000 sre_parse.py:738(fix_flags)
        3    0.002    0.001    0.002    0.001 _weakrefset.py:26(__exit__)
        1    0.002    0.002    0.003    0.003 threading.py:507(set)
        2    0.002    0.001    0.002    0.001 datetime.py:1002(__new__)
        1    0.002    0.002    0.002    0.002 selectors.py:70(BaseSelector)
        1    0.001    0.001    0.019    0.019 token.py:1(<module>)
        5    0.001    0.000    0.004    0.001 datetime.py:646(__new__)
        1    0.001    0.001    0.001    0.001 core.py:2671(PowerSupply)
       15    0.001    0.000    0.001    0.000 {method 'endswith' of 'str' objects}
        1    0.001    0.001    0.001    0.001 subprocess.py:742(Popen)
        8    0.001    0.000    0.001    0.000 <frozen importlib._bootstrap>:144(__enter__)
        1    0.001    0.001    0.004    0.004 __init__.py:335(__init__)
        1    0.001    0.001    0.001    0.001 core.py:947(LargeMotor)
        1    0.001    0.001    0.007    0.007 fnmatch.py:11(<module>)
       23    0.001    0.000    0.001    0.000 <frozen importlib._bootstrap>:288(cb)
        3    0.001    0.000    0.001    0.000 __init__.py:99(CFunctionType)
        3    0.001    0.000    0.001    0.000 _weakrefset.py:20(__enter__)
        1    0.001    0.001    0.001    0.001 {built-in method sysconf}
        8    0.001    0.000    0.001    0.000 <frozen importlib._bootstrap>:141(__init__)
        3    0.001    0.000    0.005    0.002 datetime.py:1300(__new__)
        8    0.001    0.000    0.529    0.066 re.py:217(compile)
       28    0.001    0.000    0.001    0.000 functools.py:339(__hash__)
        5    0.001    0.000    0.002    0.000 posixpath.py:60(isabs)
        1    0.001    0.001    0.001    0.001 core.py:1870(ColorSensor)
        1    0.001    0.001    0.009    0.009 threading.py:1194(__init__)
       34    0.001    0.000    0.001    0.000 {built-in method sizeof}
        1    0.001    0.001    0.001    0.001 threading.py:210(__init__)
        1    0.001    0.001    0.001    0.001 core.py:3142(Sound)
       15    0.001    0.000    0.001    0.000 <frozen importlib._bootstrap>:1616(get_filename)
       18    0.001    0.000    0.001    0.000 <frozen importlib._bootstrap>:1985(<genexpr>)
        1    0.001    0.001    0.001    0.001 datetime.py:978(time)
       18    0.001    0.000    0.001    0.000 {built-in method hash}
       15    0.001    0.000    0.001    0.000 {built-in method _fix_co_filename}
        2    0.001    0.001    0.010    0.005 <frozen importlib._bootstrap>:2102(path_hook_for_FileFinder)
        2    0.001    0.000    0.004    0.002 <frozen importlib._bootstrap>:1726(is_package)
        1    0.001    0.001    0.001    0.001 core.py:2531(ButtonEVIO)
        1    0.001    0.001    0.001    0.001 core.py:2055(GyroSensor)
        1    0.001    0.001    0.001    0.001 numbers.py:272(Rational)
        6    0.001    0.000    0.017    0.003 {built-in method issubclass}
        1    0.001    0.001    0.001    0.001 core.py:1791(I2cSensor)
        5    0.001    0.000    0.001    0.000 datetime.py:252(_check_date_fields)
        2    0.001    0.000    0.001    0.000 {built-in method repr}
        5    0.001    0.000    0.001    0.000 datetime.py:263(_check_time_fields)
        1    0.001    0.001    0.001    0.001 threading.py:198(Condition)
        1    0.001    0.001    0.001    0.001 datetime.py:283(timedelta)
        1    0.001    0.001    0.002    0.002 core.py:831(stop)
        6    0.001    0.000    0.001    0.000 {method 'split' of 'str' objects}
       21    0.001    0.000    0.001    0.000 sre_compile.py:25(_identityfunction)
        1    0.001    0.001    0.005    0.005 functools.py:406(decorating_function)
        1    0.001    0.001    0.006    0.006 core.py:2963(VarScreenInfo)
        2    0.001    0.000    0.001    0.000 <frozen importlib._bootstrap>:1697(__init__)
        1    0.001    0.001    0.001    0.001 core.py:2478(ButtonBase)
        5    0.001    0.000    0.001    0.000 posixpath.py:38(_get_sep)
        1    0.001    0.001    0.057    0.057 core.py:956(__init__)
        1    0.001    0.001    0.001    0.001 core.py:95(<listcomp>)
        3    0.001    0.000    0.001    0.000 {method 'acquire' of '_thread.lock' objects}
        1    0.001    0.001    0.001    0.001 core.py:2212(LightSensor)
        3    0.001    0.000    0.001    0.000 datetime.py:1832(_create)
        1    0.001    0.001    0.002    0.002 threading.py:493(__init__)
        6    0.001    0.000    0.001    0.000 _weakrefset.py:70(__contains__)
        1    0.001    0.001    0.001    0.001 threading.py:329(notify)
       20    0.001    0.000    0.001    0.000 {method 'items' of 'dict' objects}
        3    0.001    0.000    0.001    0.000 _weakrefset.py:16(__init__)
        1    0.000    0.000    0.000    0.000 datetime.py:909(tzinfo)
        1    0.000    0.000    0.128    0.128 {built-in method __import__}
       10    0.000    0.000    0.000    0.000 <frozen importlib._bootstrap>:1729(<genexpr>)
        1    0.000    0.000    0.000    0.000 core.py:1987(UltrasonicSensor)
        8    0.000    0.000    0.000    0.000 sre_parse.py:146(__setitem__)
        1    0.000    0.000    0.000    0.000 threading.py:482(Event)
        1    0.000    0.000    0.000    0.000 tokenize.py:224(Untokenizer)
        1    0.000    0.000    0.001    0.001 threading.py:352(notify_all)
        5    0.000    0.000    0.000    0.000 datetime.py:45(_days_in_month)
        1    0.000    0.000    0.000    0.000 selectors.py:194(_BaseSelectorImpl)
        2    0.000    0.000    0.001    0.000 tokenize.py:112(maybe)
        3    0.000    0.000    0.000    0.000 _weakrefset.py:52(_commit_removals)
        1    0.000    0.000    0.000    0.000 selectors.py:331(PollSelector)
        5    0.000    0.000    0.000    0.000 datetime.py:275(_check_tzinfo_arg)
        1    0.000    0.000    0.000    0.000 threading.py:444(BoundedSemaphore)
        3    0.000    0.000    0.000    0.000 {method 'replace' of 'str' objects}
        1    0.000    0.000    0.000    0.000 core.py:993(ActuonixL1250Motor)
        1    0.000    0.000    0.001    0.001 threading.py:897(_set_tstate_lock)
        1    0.000    0.000    0.001    0.001 tokenize.py:111(any)
        1    0.000    0.000    0.000    0.000 selectors.py:278(SelectSelector)
        1    0.000    0.000    0.005    0.005 datetime.py:485(__neg__)
        6    0.000    0.000    0.000    0.000 <frozen importlib._bootstrap>:1311(is_package)
        1    0.000    0.000    0.000    0.000 tokenize.py:97(TokenInfo)
        1    0.000    0.000    0.000    0.000 core.py:2965(FbBitField)
        1    0.000    0.000    0.000    0.000 subprocess.py:380(TimeoutExpired)
        3    0.000    0.000    0.000    0.000 datetime.py:40(_days_before_year)
        6    0.000    0.000    0.000    0.000 {method 'pop' of 'dict' objects}
        1    0.000    0.000    0.000    0.000 __init__.py:414(LibraryLoader)
        1    0.000    0.000    0.000    0.000 subprocess.py:366(CalledProcessError)
        1    0.000    0.000    0.000    0.000 core.py:2121(InfraredSensor)
        2    0.000    0.000    0.000    0.000 sre_parse.py:72(opengroup)
        1    0.000    0.000    0.000    0.000 __init__.py:345(_FuncPtr)
       11    0.000    0.000    0.000    0.000 {method '__contains__' of 'frozenset' objects}
        5    0.000    0.000    0.484    0.097 {built-in method next}
        1    0.000    0.000    0.000    0.000 core.py:1838(TouchSensor)
        1    0.000    0.000    0.000    0.000 _endian.py:23(_swapped_meta)
        1    0.000    0.000    0.000    0.000 __init__.py:318(CDLL)
        1    0.000    0.000    0.000    0.000 __init__.py:163(c_short)
        2    0.000    0.000    0.000    0.000 sre_parse.py:83(closegroup)
        2    0.000    0.000    0.000    0.000 {built-in method S_IMODE}
        1    0.000    0.000    0.000    0.000 subprocess.py:363(SubprocessError)
        1    0.000    0.000    0.000    0.000 threading.py:1162(Timer)
        1    0.000    0.000    0.000    0.000 __init__.py:221(c_ubyte)
       12    0.000    0.000    0.000    0.000 {method 'isidentifier' of 'str' objects}
        2    0.000    0.000    0.002    0.001 <frozen importlib._bootstrap>:92(_path_isdir)
        1    0.000    0.000    0.000    0.000 core.py:970(MediumMotor)
        1    0.000    0.000    0.000    0.000 selectors.py:382(EpollSelector)
        1    0.000    0.000    0.000    0.000 threading.py:88(_RLock)
        1    0.000    0.000    0.000    0.000 core.py:1016(ActuonixL12100Motor)
        1    0.000    0.000    0.000    0.000 {built-in method sum}
        1    0.000    0.000    0.000    0.000 functools.py:370(lru_cache)
        1    0.000    0.000    0.000    0.000 threading.py:364(Semaphore)
        5    0.000    0.000    0.000    0.000 {built-in method all}
        1    0.000    0.000    0.000    0.000 selectors.py:50(_SelectorMapping)
        3    0.000    0.000    0.000    0.000 {method 'find' of 'str' objects}
        1    0.000    0.000    0.000    0.000 {built-in method dlopen}
        2    0.000    0.000    0.000    0.000 __init__.py:415(__init__)
        3    0.000    0.000    0.000    0.000 {method 'translate' of 'bytearray' objects}
        1    0.000    0.000    0.000    0.000 __init__.py:238(c_char_p)
        1    0.000    0.000    0.000    0.000 threading.py:1211(_DummyThread)
        1    0.000    0.000    0.000    0.000 threading.py:249(_is_owned)
        5    0.000    0.000    0.000    0.000 {built-in method S_ISDIR}
        3    0.000    0.000    0.000    0.000 {method 'remove' of 'list' objects}
        2    0.000    0.000    0.000    0.000 {method 'decode' of 'bytes' objects}
        1    0.000    0.000    0.000    0.000 threading.py:894(_set_ident)
        2    0.000    0.000    0.000    0.000 {built-in method _getframe}
        1    0.000    0.000    0.000    0.000 __init__.py:154(py_object)
        1    0.000    0.000    0.000    0.000 __init__.py:374(PyDLL)
        2    0.000    0.000    0.000    0.000 {built-in method max}
        2    0.000    0.000    0.000    0.000 {method 'clear' of 'dict' objects}
        3    0.000    0.000    0.000    0.000 {method '__subclasses__' of 'type' objects}
        3    0.000    0.000    0.000    0.000 {method 'remove' of 'set' objects}
        3    0.000    0.000    0.000    0.000 {method '__subclasshook__' of 'object' objects}
        1    0.000    0.000    0.000    0.000 numbers.py:12(Number)
        1    0.000    0.000    0.000    0.000 threading.py:1192(_MainThread)
        1    0.000    0.000    0.000    0.000 {method 'update' of 'dict' objects}
        1    0.000    0.000    0.000    0.000 __init__.py:171(c_long)
        1    0.000    0.000    0.000    0.000 __init__.py:167(c_ushort)
        3    0.000    0.000    0.000    0.000 {built-in method globals}
        1    0.000    0.000    0.000    0.000 _endian.py:46(BigEndianStructure)
        1    0.000    0.000    0.000    0.000 __init__.py:250(c_void_p)
        2    0.000    0.000    0.000    0.000 {method 'strip' of 'bytes' objects}
        1    0.000    0.000    0.000    0.000 threading.py:724(BrokenBarrierError)
        1    0.000    0.000    0.000    0.000 __init__.py:228(c_byte)
        1    0.000    0.000    0.000    0.000 __init__.py:263(c_wchar)
        1    0.000    0.000    0.000    0.000 __init__.py:233(c_char)
        1    0.000    0.000    0.000    0.000 __init__.py:175(c_ulong)
        1    0.000    0.000    0.000    0.000 __init__.py:260(c_wchar_p)
        1    0.000    0.000    0.000    0.000 __init__.py:214(c_ulonglong)
        1    0.000    0.000    0.000    0.000 __init__.py:210(c_longlong)
        1    0.000    0.000    0.000    0.000 {method 'group' of '_sre.SRE_Match' objects}
        1    0.000    0.000    0.000    0.000 __init__.py:255(c_bool)
        1    0.000    0.000    0.000    0.000 __init__.py:200(c_longdouble)
        1    0.000    0.000    0.000    0.000 tokenize.py:221(StopTokenizing)
        1    0.000    0.000    0.000    0.000 __init__.py:196(c_double)
        1    0.000    0.000    0.000    0.000 __init__.py:192(c_float)
        1    0.000    0.000    0.000    0.000 tokenize.py:219(TokenError)
        1    0.000    0.000    0.000    0.000 {built-in method _set_sentinel}
        1    0.000    0.000    0.000    0.000 {method 'release' of '_thread.lock' objects}
        1    0.000    0.000    0.000    0.000 {method 'values' of 'dict' objects}
        1    0.000    0.000    0.000    0.000 {method 'disable' of '_lsprof.Profiler' objects}
</pre>