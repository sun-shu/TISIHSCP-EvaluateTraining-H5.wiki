
https://ant-design-mobile.antgroup.com/zh/components/calendar/calendar

_由于设计更新，Calendar 组件将被移除。请使用 CalendarPickerView 组件。_

但是CalendarPickerView 组件暂时没办法满足跳转到默认日期，所以还是用回Calendar 。
```

const DatePickerComponent = ({dateRange, currentDate, setCurrentDate}) => {

    const [val, setVal] = useState<Date | null>(currentDate)
    const [visible1, setVisible1] = useState(false)

    const ref1 = useRef<CalendarPickerRef>(null)

    return (<>
        <div
            className="w-full mt-[40px] h-[52px] px-6 py-3 bg-white shadow flex-col justify-start items-end gap-4 inline-flex">
            <div className="self-stretch justify-between items-center inline-flex">
                <div
                    className="text-gray-600 text-xl font-bold font-['Alibaba PuHuiTi 3.0']">{dayjs(currentDate).format('YYYY-MM-DD')}
                </div>
                <div className="w-6 h-6 relative" onClick={() => {
                    setVisible1(true)
                    setVal(currentDate)

                    ref1.current?.jumpTo({year: dayjs(currentDate).year(), month: dayjs(currentDate).month() + 1})
                }}>
                    <img src={ChangDateIcon} alt="" className="w-full h-full"/>
                </div>
            </div>

            <Popup
                visible={visible1}
                closeOnMaskClick
                onClose={() => {
                    setVisible1(false)
                }}
                bodyStyle={{height: '420px'}}
            >
                <div style={{padding: '12px', height: '360px'}}>
                    <Calendar
                        value={val}
                        ref={ref1}
                        onChange={(val) => {
                            setVal(val)
                        }}
                        selectionMode='single'
                        defaultValue={currentDate}
                        shouldDisableDate={(date) => {
                            const dates = [16, 17, 18, 19]
                            const d = dayjs(date).date()
                            return !dates.includes(d)
                        }}
                        renderLabel={date => {
                            const dates = [16, 17, 18, 19]
                            const d = dayjs(date).date()
                            if (dates.includes(d)) {
                                return (
                                    <Badge color='#87d068' content={Badge.dot}/>
                                )
                            }
                        }}
                    />
                </div>

                <div className="relative bg-white pr-[24px] text-right" onClick={() => {
                    setVisible1(false)
                    setCurrentDate(val)

                }}>
                    <Button color="primary">确认</Button>
                </div>
            </Popup>


        </div>
    </>)
}


```